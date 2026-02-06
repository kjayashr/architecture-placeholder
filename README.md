# Outlook Email Webhook Architecture

> Replacing Zapier with a self-hosted solution using Microsoft Graph API, EC2, and Supabase.

---

## Overview

This document outlines the architecture for a real-time email processing pipeline that listens for new emails in a specific Outlook folder, fetches email details (body, sender, subject, etc.), and processes them reliably with zero data loss.

### Core Principles

- **Real-time** via Microsoft Graph Webhooks
- **Zero data loss** via Delta Query catch-up polling
- **Idempotent processing** via deduplication in Supabase
- **Self-hosted** on existing EC2 infrastructure

---

## High-Level Architecture

```mermaid
graph TB
    subgraph Microsoft
        OL[Outlook Mailbox - Specific Folder]
        MG[Microsoft Graph API]
    end

    subgraph AWS_EC2[AWS EC2]
        WH[Webhook Endpoint - POST /webhook/outlook]
        DP[Delta Poller - Cron Every 5 min]
        EP[Email Processor]
    end

    subgraph Supabase
        DB[(emails_processed table)]
        DT[(delta_tokens table)]
    end

    OL -->|New email arrives| MG
    MG -->|POST notification| WH
    WH -->|Fetch full email via Graph API| MG
    WH --> EP
    DP -->|Delta query for missed emails| MG
    DP --> EP
    EP -->|Check dedup and store| DB
    DP -->|Read and write delta token| DT
```

---

## Detailed Flow: Webhook (Happy Path)

This is the real-time path. When a new email lands in the target Outlook folder, Microsoft sends a notification to our EC2 service.

```mermaid
sequenceDiagram
    participant Outlook as Outlook Folder
    participant Graph as Microsoft Graph API
    participant EC2 as EC2 Webhook Endpoint
    participant Supa as Supabase

    Outlook->>Graph: New email received
    Graph->>EC2: POST /webhook/outlook with resourceData.id
    EC2->>Graph: GET /messages/id to fetch full email details
    Graph-->>EC2: Returns email body, sender, subject, etc.
    EC2->>Supa: SELECT from emails_processed WHERE message_id = id
    alt Already processed
        Supa-->>EC2: Record exists so skip
    else New email
        EC2->>Supa: INSERT into emails_processed
        EC2->>EC2: Trigger downstream service
    end
```

---

## Detailed Flow: Delta Query (Catch-Up Safety Net)

Runs every 5 minutes via a cron job on EC2. Catches any emails that the webhook may have missed due to downtime, timeouts, or transient failures.

```mermaid
sequenceDiagram
    participant Cron as EC2 Delta Poller
    participant Graph as Microsoft Graph API
    participant Supa as Supabase

    Cron->>Supa: GET latest delta_token for folder
    Supa-->>Cron: Returns delta_token or null if first run
    Cron->>Graph: GET /mailFolders/folderId/messages/delta with deltatoken
    Graph-->>Cron: Returns changed and new messages plus new delta_token

    loop For each message in response
        Cron->>Supa: SELECT from emails_processed WHERE message_id = id
        alt Already processed
            Supa-->>Cron: Record exists so skip
        else New email
            Cron->>Graph: GET /messages/id for full details
            Graph-->>Cron: Returns full email details
            Cron->>Supa: INSERT into emails_processed
            Cron->>Cron: Trigger downstream service
        end
    end

    Cron->>Supa: UPDATE delta_tokens SET token = new_delta_token
```

---

## Combined Architecture: Zero Data Loss

```mermaid
graph LR
    subgraph Ingestion
        A[Webhook - Real-time] --> C[Dedup Layer]
        B[Delta Poller - Every 5 min] --> C
    end

    subgraph Supabase_Layer[Supabase]
        C -->|Check message_id| D[(emails_processed)]
    end

    subgraph Processing
        C -->|New email| E[Email Processor]
        E --> F[Your Downstream Service]
    end
```

---

## Supabase Schema

### `emails_processed`

| Column          | Type        | Description                                    |
|-----------------|-------------|------------------------------------------------|
| `id`            | uuid (PK)   | Auto-generated                                 |
| `message_id`    | text UNIQUE | Microsoft Graph message ID used as dedup key   |
| `sender_email`  | text        | Sender email address                           |
| `sender_name`   | text        | Sender display name                            |
| `subject`       | text        | Email subject line                             |
| `body`          | text        | Email body in HTML or plain text               |
| `received_at`   | timestamptz | When the email was received in Outlook         |
| `processed_at`  | timestamptz | When we processed it                           |
| `source`        | text        | Either `webhook` or `delta_poll`               |
| `status`        | text        | One of `processed`, `failed`, or `pending`     |
| `retry_count`   | int         | Number of retry attempts (default 0)           |
| `error_message` | text        | Last error message if status is failed         |
| `created_at`    | timestamptz | Row creation time (default now)                |

### `delta_tokens`

| Column          | Type        | Description                                    |
|-----------------|-------------|------------------------------------------------|
| `id`            | uuid (PK)   | Auto-generated                                 |
| `folder_id`     | text UNIQUE | Outlook folder ID                              |
| `delta_token`   | text        | Latest delta token from Graph API              |
| `updated_at`    | timestamptz | Last updated timestamp                         |

### `graph_subscriptions`

| Column                       | Type        | Description                                    |
|------------------------------|-------------|------------------------------------------------|
| `id`                         | uuid (PK)   | Auto-generated                                 |
| `subscription_id`            | text UNIQUE | Graph API subscription ID                      |
| `resource`                   | text        | Subscribed resource path                       |
| `notification_url`           | text        | Webhook URL for change notifications           |
| `lifecycle_notification_url` | text        | Webhook URL for lifecycle notifications        |
| `expiration`                 | timestamptz | Subscription expiry (max ~3 days for mail)     |
| `client_state`               | text        | Secret string for validating notifications     |
| `created_at`                 | timestamptz | Row creation time                              |
| `updated_at`                 | timestamptz | Last renewal timestamp                         |

---

## Subscription Lifecycle

### How long does a subscription last?

For Outlook mail resources (messages), the maximum subscription lifetime is **4,230 minutes**, which is just under 3 days. For subscriptions that include resource data (rich notifications), the lifetime drops to just **1,440 minutes**, which is under 1 day.

This means you must actively manage subscription renewal. If you forget to renew, Microsoft silently stops sending notifications with no error or warning.

### Should we check always?

Yes. You should not rely on a single cron timer alone. There are three complementary strategies to ensure the subscription stays alive:

**Strategy 1: Scheduled renewal cron.** Run a cron every 12 hours that checks the subscription expiry stored in Supabase. If it is within 6 hours of expiring, renew it via PATCH. This is your primary renewal mechanism.

**Strategy 2: Lifecycle notifications from Microsoft.** Microsoft Graph supports special **lifecycle notifications** that alert you when your subscription is at risk. When creating the subscription, you can provide a `lifecycleNotificationUrl` endpoint. Microsoft will send three types of lifecycle events to this URL: `reauthorizationRequired` (your app needs to re-authenticate), `subscriptionRemoved` (Microsoft removed your subscription, for example due to prolonged webhook failures), and `missed` (some change notifications were missed and you should do a delta sync). These are extremely valuable because they give you a real-time signal that something is wrong, rather than discovering it minutes or hours later.

**Strategy 3: Delta poller as the ultimate safety net.** Even if both the cron and lifecycle notifications fail, the delta poller catches any missed emails. This is the final layer of defense.

### Subscription creation with lifecycle notifications

When creating a subscription, include the `lifecycleNotificationUrl` alongside the regular `notificationUrl`:

```json
POST https://graph.microsoft.com/v1.0/subscriptions
{
  "changeType": "created",
  "notificationUrl": "https://your-ec2-domain/webhook/outlook",
  "lifecycleNotificationUrl": "https://your-ec2-domain/webhook/lifecycle",
  "resource": "/users/{userId}/mailFolders('{folderId}')/messages",
  "expirationDateTime": "2025-02-08T00:00:00.0000000Z",
  "clientState": "your-secret-client-state"
}
```

### Lifecycle flow

```mermaid
graph TD
    A[App Starts] --> B{Subscription exists in Supabase?}
    B -->|No| C[Create new subscription with lifecycleNotificationUrl]
    B -->|Yes| D{Is it expired?}
    D -->|No| E[Use existing subscription]
    D -->|Yes| C
    C --> F[Store subscription_id plus expiry in Supabase]
    F --> G[Renewal cron runs every 12 hours]
    G --> H{Expiring within 6 hours?}
    H -->|Yes| I[PATCH /subscriptions/id to extend]
    H -->|No| J[No action needed]
    I --> F
```

### Handling lifecycle notifications

```mermaid
sequenceDiagram
    participant Graph as Microsoft Graph
    participant EC2 as EC2 Lifecycle Endpoint
    participant Supa as Supabase

    alt reauthorizationRequired
        Graph->>EC2: POST /webhook/lifecycle
        EC2->>EC2: Refresh OAuth token
        EC2->>Graph: PATCH subscription to renew
    else subscriptionRemoved
        Graph->>EC2: POST /webhook/lifecycle
        EC2->>Graph: POST /subscriptions to create new
        EC2->>Supa: Update subscription record
    else missed
        Graph->>EC2: POST /webhook/lifecycle
        EC2->>EC2: Trigger immediate delta sync
    end
```

### Important notes on lifecycle notifications

You cannot add the `lifecycleNotificationUrl` to an existing subscription by updating it. You must delete the existing subscription and create a new one with the property included during creation.

The `lifecycleNotificationUrl` endpoint must pass the same validation handshake as the regular `notificationUrl`. Microsoft will POST a validation token to this URL and your server must echo it back.

---

## Microsoft Azure AD Setup

Before any of this works, you need to register an application in Azure.

```mermaid
graph TD
    A[Azure Portal] --> B[App Registrations then New Registration]
    B --> C[Get client_id and tenant_id]
    C --> D[Create client_secret]
    D --> E[API Permissions]
    E --> F[Add Mail.Read as Application type]
    F --> G[Grant Admin Consent]
    G --> H[Store credentials securely in EC2 env vars]
```

### Required API Permissions

| Permission         | Type        | Purpose                              |
|--------------------|-------------|--------------------------------------|
| `Mail.Read`        | Application | Read emails from the mailbox         |
| `Mail.ReadBasic`   | Application | Read basic mail properties           |

---

## EC2 Service Components

```mermaid
graph TD
    subgraph EC2_Instance[EC2 Instance]
        A[Express or FastAPI Server]
        B[POST /webhook/outlook - Receives change notifications]
        C[POST /webhook/validate - Handles Graph validation handshake]
        L[POST /webhook/lifecycle - Handles lifecycle notifications]
        D[Delta Poller - Cron every 5 min]
        E[Subscription Manager - Cron every 12 hours]
        F[Email Processor - Fetch and store and forward]
    end

    A --> B
    A --> C
    A --> L
    A --> D
    A --> E
    B --> F
    D --> F
    L --> D
    L --> E
```

---

## Failure Scenarios and Recovery (Detailed)

### Scenario 1: EC2 is down when a new email arrives

**What happens:** A new email lands in the Outlook folder. Microsoft Graph detects the change and attempts to POST a notification to your webhook endpoint. Since EC2 is down, the request fails with a connection timeout or refused error.

**Graph retry behavior:** Microsoft will retry the notification a few times over the next few minutes. If all retries fail, the notification is dropped permanently. Microsoft does not queue notifications indefinitely.

**How we recover:** Once EC2 comes back online, the delta poller runs on its next scheduled interval (every 5 minutes). It reads the last saved delta token from Supabase, sends a delta query to Graph API, and receives all emails that arrived since the last successful sync. Each email is checked against the `emails_processed` table. If it has not been processed, it gets inserted and sent to the downstream service. This guarantees zero data loss even if the server was down for hours or days.

**Diagram:**

```mermaid
sequenceDiagram
    participant Email as New Email
    participant Graph as Microsoft Graph
    participant EC2 as EC2 (DOWN)
    participant EC2Up as EC2 (RECOVERED)
    participant Supa as Supabase

    Email->>Graph: Email arrives in folder
    Graph--xEC2: POST notification FAILS (server down)
    Graph--xEC2: Retry 1 FAILS
    Graph--xEC2: Retry 2 FAILS
    Note over Graph: Notification dropped

    Note over EC2Up: Server comes back online
    EC2Up->>Supa: Read last delta_token
    EC2Up->>Graph: Delta query with token
    Graph-->>EC2Up: Returns missed emails
    EC2Up->>Supa: Dedup check and INSERT
    EC2Up->>EC2Up: Process emails successfully
```

---

### Scenario 2: Webhook endpoint returns a 5xx error

**What happens:** EC2 is running but your application throws an unhandled exception, runs out of memory, or hits a bug while handling the incoming webhook notification. Microsoft receives a 500 or 503 response.

**Graph retry behavior:** Microsoft will retry the notification. However, if your application keeps returning errors, the retries will eventually stop. Persistent failures (over multiple days) can cause Microsoft to automatically delete your subscription entirely.

**How we recover:** The delta poller catches any missed emails on its next run. Additionally, you should have proper error handling and logging around the webhook handler so transient bugs can be identified and fixed quickly. If the subscription gets deleted due to prolonged failures, the subscription manager cron detects this and recreates it.

---

### Scenario 3: Graph subscription expires silently

**What happens:** Microsoft Graph webhook subscriptions for mail have a maximum lifetime of 4,230 minutes (just under 3 days). If you are using rich notifications with resource data, this drops to just 1,440 minutes (under 1 day). If you do not renew the subscription before it expires, Microsoft simply stops sending notifications. There is no error, no warning, and no final notification on the regular webhook URL. Your endpoint just goes silent.

**Why this is dangerous:** If you are only relying on the webhook and not monitoring subscription health, you could go days without realizing you are missing emails. Everything looks fine from your side because no errors are thrown. You only discover the problem when someone asks why their email was not processed.

**How we recover (multiple layers):**

**Layer 1: Lifecycle notifications.** When creating the subscription, we include a `lifecycleNotificationUrl`. Microsoft sends a `subscriptionRemoved` lifecycle event if it deletes your subscription (for example, due to repeated webhook failures). It also sends a `reauthorizationRequired` event if your OAuth token has expired. When we receive either of these, we immediately recreate or renew the subscription. Microsoft also sends `missed` events when it knows some change notifications were not delivered, which triggers an immediate delta sync.

**Layer 2: Renewal cron.** A cron job runs every 12 hours and checks the stored expiry in Supabase. If the subscription expires within the next 6 hours, it sends a PATCH request to extend it. If the subscription has already expired or no longer exists (GET returns 404), it creates a new one.

**Layer 3: Delta poller.** Even if both lifecycle notifications and the renewal cron fail, the delta poller catches all missed emails on its next run. This is the final safety net.

**Diagram:**

```mermaid
sequenceDiagram
    participant Cron as Subscription Manager Cron
    participant Lifecycle as Lifecycle Notification Handler
    participant Supa as Supabase
    participant Graph as Microsoft Graph

    Note over Cron: Runs every 12 hours
    Cron->>Supa: Read subscription expiry
    alt Expiring within 6 hours
        Cron->>Graph: PATCH /subscriptions/id to renew
        Graph-->>Cron: Updated expiry returned
        Cron->>Supa: Update stored expiry
    else Already expired or missing
        Cron->>Graph: POST /subscriptions to create new
        Graph-->>Cron: New subscription_id and expiry
        Cron->>Supa: Insert new subscription record
    else Still valid
        Cron->>Cron: No action needed
    end

    Note over Lifecycle: Triggered by Microsoft
    alt subscriptionRemoved event
        Graph->>Lifecycle: POST /webhook/lifecycle
        Lifecycle->>Graph: POST /subscriptions to create new
        Lifecycle->>Supa: Update subscription record
    else reauthorizationRequired event
        Graph->>Lifecycle: POST /webhook/lifecycle
        Lifecycle->>Lifecycle: Refresh OAuth token
        Lifecycle->>Graph: PATCH /subscriptions/id to renew
    else missed event
        Graph->>Lifecycle: POST /webhook/lifecycle
        Lifecycle->>Lifecycle: Trigger immediate delta sync
    end
```

---

### Scenario 4: Duplicate notifications received

**What happens:** Microsoft Graph occasionally sends duplicate notifications for the same email. This can happen when the webhook returns a 200 but the response was slow and Graph retried. It can also happen when both the webhook and the delta poller pick up the same email within the same time window.

**How we recover:** Every email has a unique `message_id` from Microsoft Graph. The `emails_processed` table has a UNIQUE constraint on the `message_id` column. When a duplicate arrives, the INSERT fails with a unique constraint violation. The application catches this error gracefully and simply skips processing. This means the downstream service is never triggered twice for the same email.

---

### Scenario 5: Supabase is temporarily unavailable

**What happens:** Your EC2 service receives a webhook notification or the delta poller finds new emails, but Supabase is unreachable. This means you cannot check for duplicates, cannot store the email record, and cannot read delta tokens.

**How we recover:** The application implements retry logic with exponential backoff. On the first failure, it waits 1 second and retries. Then 2 seconds, 4 seconds, 8 seconds, up to a maximum of 60 seconds. If Supabase remains down after all retries, the email is logged locally to a file or in-memory queue on EC2. Once Supabase recovers, a recovery process reads the local queue and processes any pending emails. The delta poller will also catch these emails on its next successful run, providing a second layer of recovery.

**Diagram:**

```mermaid
sequenceDiagram
    participant EC2 as EC2 Service
    participant Supa as Supabase (DOWN)
    participant Local as Local Queue on EC2
    participant SupaUp as Supabase (RECOVERED)

    EC2->>Supa: Try INSERT email record
    Supa--xEC2: Connection refused
    EC2->>Supa: Retry after 1s
    Supa--xEC2: Connection refused
    EC2->>Supa: Retry after 2s
    Supa--xEC2: Connection refused
    EC2->>Local: Write email to local queue file

    Note over SupaUp: Supabase recovers
    EC2->>Local: Read pending emails from queue
    EC2->>SupaUp: INSERT email records
    SupaUp-->>EC2: Success
```

---

### Scenario 6: Email processed but downstream service fails

**What happens:** The email is successfully fetched from Graph API and stored in Supabase with status `processed`. However, the downstream service (whatever action you want to take with the email) fails. Maybe the downstream API is down, returns an error, or times out.

**How we recover:** Instead of marking the email as `processed` immediately, we first mark it as `pending`. After the downstream service responds successfully, we update the status to `processed`. If the downstream service fails, we update the status to `failed` and increment the `retry_count`. A separate retry cron job runs every few minutes and picks up all records with status `failed` and `retry_count` below a threshold (for example, 5). It retries the downstream call. If it succeeds, the status flips to `processed`. If all retries are exhausted, the status moves to `dead_letter` and an alert is sent for manual review.

**Diagram:**

```mermaid
stateDiagram-v2
    [*] --> pending: Email received and stored
    pending --> processed: Downstream service succeeds
    pending --> failed: Downstream service fails
    failed --> pending: Retry cron picks it up
    failed --> dead_letter: Max retries exceeded
    dead_letter --> pending: Manual intervention and re-queue
```

---

### Scenario 7: Delta token becomes invalid or corrupted

**What happens:** The delta token stored in Supabase becomes invalid. This can happen if too much time has passed since the last delta sync (Microsoft expires old tokens), if the token was corrupted during storage, or if the mailbox underwent a significant change (like a migration).

**How we recover:** When the delta query returns a 400 or 410 error indicating an invalid token, the application catches this error and performs a full initial sync. It sends a delta query without any token, which returns all current messages in the folder along with a fresh delta token. Each message is checked against `emails_processed` for deduplication. The new delta token is saved to Supabase, and normal incremental syncs resume from that point.

---

### Scenario 8: High volume of emails arrives at once

**What happens:** A sudden burst of 500 or more emails lands in the folder within a short window. Microsoft Graph batches notifications, so your webhook might receive a flood of POST requests simultaneously. This could overwhelm your EC2 instance, cause request queuing, or trigger rate limits on the Graph API when you try to fetch full email details.

**How we recover:** The webhook handler should be lightweight. It should accept the notification, extract the message_id, push it to an in-memory queue or a Supabase queue table, and return 202 immediately. A separate worker process picks items from the queue and fetches full email details with rate limiting (respecting Graph API limits of roughly 10,000 requests per 10 minutes per app). This decouples ingestion from processing and prevents the webhook from becoming a bottleneck.

---

## Architecture Q&A

### Q: Why not just use polling and skip webhooks entirely?

Polling alone introduces latency. If you poll every 5 minutes, an email could sit unprocessed for up to 5 minutes. If you poll every 30 seconds, you are making thousands of unnecessary API calls per day when no new emails exist, which wastes compute, risks hitting Graph API rate limits, and increases Supabase reads for no reason. The webhook gives you near-instant notification (typically under 10 seconds) while the delta poller serves only as a safety net. This hybrid approach gives you the best of both worlds: speed and reliability.

### Q: Why not just use webhooks and skip delta polling?

Because webhooks are not guaranteed. Microsoft Graph documentation explicitly states that notifications are best-effort. Network issues, server restarts, Graph outages, or slow responses from your endpoint can all cause missed notifications. Without the delta poller, you have a blind spot. Any email that arrives during a missed webhook becomes permanently lost. The delta poller closes this gap completely.

### Q: What happens if both the webhook and delta poller are down simultaneously?

This would mean your entire EC2 instance is down. In this case, no emails are processed during the downtime. However, no data is lost. When EC2 recovers, the delta poller reads the last saved delta token and catches up on all emails that arrived during the outage. The only impact is a delay in processing. If you need even higher availability, you could run a second EC2 instance in a different availability zone with the same delta poller logic, using Supabase as the shared coordination layer to prevent duplicate processing.

### Q: Can we monitor multiple Outlook folders?

Yes. Each folder would have its own Graph subscription and its own delta token entry in the `delta_tokens` table. The webhook endpoint can handle notifications for multiple subscriptions by inspecting the `subscriptionId` in the incoming payload and routing accordingly. The `emails_processed` table already supports this since the `message_id` from Graph is globally unique across folders.

### Q: Why store the subscription details in Supabase instead of just in memory or env vars?

Because EC2 instances can restart, deploy, or crash. If the subscription ID and expiry are only in memory, you lose track of your active subscription on every restart. This means you would create a new subscription every time, potentially hitting Graph API limits on the number of active subscriptions per app. Storing it in Supabase ensures that after a restart, the application can check if a valid subscription already exists and reuse it.

### Q: What if Microsoft changes the message_id after we store it?

Microsoft Graph message IDs are immutable for the lifetime of the message. They do not change if the email is moved between folders, marked as read, or modified in any way. The only scenario where you might see a different ID is if the email is deleted and re-delivered, but in that case it is effectively a new email and should be processed again. So the message_id is a safe and reliable dedup key.

### Q: How do we secure the webhook endpoint so that only Microsoft can call it?

Three layers of protection are recommended. First, use HTTPS for the webhook URL. Microsoft requires this. Second, when creating the subscription, you provide a `clientState` value (a secret string). Microsoft includes this value in every notification payload. Your webhook handler should validate that the incoming `clientState` matches what you set. If it does not match, reject the request with a 403. Third, you can validate the notification against Microsoft signing certificates for additional security, though the `clientState` check is sufficient for most use cases.

### Q: What about email attachments?

The default Graph API response for a message does not include attachment content. It only includes metadata indicating whether attachments exist. If you need attachment content, you make a separate call to `GET /messages/{id}/attachments` which returns the full attachment data including base64 encoded file content. You can store attachment metadata in a separate `email_attachments` table in Supabase or store the files in an S3 bucket and link them back to the `emails_processed` record. Keep in mind that large attachments will increase processing time and storage costs.

### Q: Should we use Application permissions or Delegated permissions?

Use Application permissions. Delegated permissions require a signed-in user and are designed for interactive apps where a user grants access via OAuth consent. Since your EC2 service runs as a background daemon with no user interaction, Application permissions with client credentials flow are the correct choice. This means an Azure AD admin must grant consent for the app to read mail, and the app can then access the specified mailbox without any user login.

### Q: What is the maximum delay between an email arriving and our service processing it?

In the happy path (webhook works), the delay is typically 1 to 10 seconds. Microsoft Graph does not guarantee instant delivery but most notifications arrive within a few seconds. In the worst case (webhook missed, relying on delta poller), the delay is up to 5 minutes (or whatever interval you set for the cron). If you need tighter guarantees, you can reduce the delta polling interval to 1 or 2 minutes, but this increases API calls and Supabase reads.

### Q: Do we need a message queue like SQS or RabbitMQ?

For low to moderate volume (under a few hundred emails per day), you do not need a separate message queue. The Supabase table with status tracking effectively acts as a simple task queue. For high volume scenarios (thousands of emails per day or bursty traffic), adding SQS between the webhook and the processor is a good idea. It decouples ingestion from processing, handles backpressure naturally, and gives you built-in retry with dead letter queues. But start simple and add complexity only when needed.

### Q: How do we handle token refresh for Azure AD authentication?

The OAuth 2.0 client credentials token has a default lifetime of about 1 hour. Your application should cache the token and refresh it before it expires. Most Microsoft SDKs (like `@azure/identity` for Node.js or `msal` for Python) handle this automatically. If you are making raw HTTP calls, store the token along with its expiry timestamp and request a new one when the current token has less than 5 minutes remaining.

---

## Environment Variables (EC2)

```
AZURE_TENANT_ID=your-tenant-id
AZURE_CLIENT_ID=your-client-id
AZURE_CLIENT_SECRET=your-client-secret

OUTLOOK_USER_ID=mailbox-user-id-or-email
OUTLOOK_FOLDER_ID=target-folder-id

SUPABASE_URL=your-supabase-url
SUPABASE_SERVICE_KEY=your-service-role-key

WEBHOOK_URL=https://your-ec2-domain/webhook/outlook
LIFECYCLE_WEBHOOK_URL=https://your-ec2-domain/webhook/lifecycle
WEBHOOK_CLIENT_STATE=a-random-secret-string-for-validation
```

---

## Summary

- **Webhook** handles the real-time happy path and replaces the Zapier trigger
- **Delta poller** is the safety net ensuring zero data loss
- **Supabase** stores processed emails, tracks delta tokens, manages subscriptions, and handles deduplication
- **Subscription manager** keeps the Graph webhook alive by renewing before expiry
- **Retry mechanism** with status tracking ensures downstream failures do not cause data loss
- All components run on your existing EC2 instance
- No per-task billing and you own the entire pipeline
