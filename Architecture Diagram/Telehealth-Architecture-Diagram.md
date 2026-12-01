# AI Telehealth Platform — Architecture Diagram (Detailed Reference)

**System Design Series · Document 2 of 5** (ERD → **Architecture** → Sequence Diagrams → API Contract → Security Deep-Dive)<br>**Updated:** 🔁 **Architecture changed from Modular Monolith to Microservices** — six services (Identity, Profiles, Scheduling, Payments, Communication, AI) behind an API Gateway, with a message broker and Outbox/Inbox messaging. Decision record: README §1.1. Sections 4, 4.5, 5, 15, 20, 21 and 23 were rewritten; Sections 6–13 and 16–18 are annotated with the service that owns them. Earlier notes still apply inside their services: scoped offline caching for the "My Appointments" screen (Section 3), the `IPaymentProvider` abstraction (Section 10), and the minimal Angular admin dashboard (v1.5).
**Stack:** ASP.NET Core 10 (Clean Architecture inside each service, CQRS/MediatR in-process) + Flutter (Clean Architecture, BLoC) + Angular (admin) + RabbitMQ + SQL Server.

> The earlier PNG showed a single "API" box and no longer matches the design, so it is replaced by the Mermaid diagrams below (Section 21 has the deployment view). The old `architecture-diagram.png` / `deployment-diagram.png` files are obsolete and can be deleted.

### Logical architecture

```mermaid
flowchart TB
  subgraph clients["Clients"]
    PF["Flutter app — Patient flavor"]
    CF["Flutter app — Consultant flavor"]
    AD["Angular admin dashboard (v1.5)"]
  end
  GW["API Gateway (YARP)<br/>routing · JWT validation · rate limiting<br/>correlation ID · response composition"]
  PF --> GW
  CF --> GW
  AD --> GW
  subgraph services["Services — one database each"]
    ID["Identity"]
    PR["Profiles"]
    SC["Scheduling"]
    PY["Payments"]
    CM["Communication<br/>SignalR hub · FCM"]
    AI["AI"]
  end
  GW --> ID
  GW --> PR
  GW --> SC
  GW --> PY
  GW --> CM
  GW --> AI
  BR[("Message broker (RabbitMQ)<br/>Outbox → broker → Inbox")]
  ID -. events .-> BR
  PR -. events .-> BR
  SC -. events .-> BR
  PY -. events .-> BR
  CM -. events .-> BR
  AI -. events .-> BR
  SC -- "sync (internal): create payment" --> PY
  CM -- "sync (internal): JoinCall" --> SC
  AI -- "sync (internal): fetch chat" --> CM
  PY --> PSP["Stripe / regional gateway"]
  AI --> LLM["LLM provider via IAIService"]
  CM --> FCM["Firebase FCM"]
  ID --> MAIL["Email provider"]
  PF <-. "WebRTC media (P2P, STUN/TURN)" .-> CF
```

---

## 1. ERD vs. Architecture Diagram — What's the Difference?

These two diagrams answer two completely different questions:

- **ERD (Entity Relationship Diagram):** answers *"how is the data stored, and how are the tables related to each other?"* — it's about persistence.
- **Architecture Diagram:** answers *"what does the whole system consist of, and how does each part talk to the others?"* — it's about components and communication.

In short: the ERD tells you the shape of the data; the architecture diagram tells you the shape of the system. Both are needed, and they should stay consistent with each other — for example, the Architecture Diagram says "there is a relational database," and the ERD says "here is exactly what that database looks like."

## 2. The Big Picture

> 🔁 The topology is the six-service diagram in the header; this section's reasoning about the *why* of each component still applies per service.

The diagram above is the final, agreed architecture for v1. Before breaking it down piece by piece, here is the reasoning behind why each component exists — understanding the *why* matters far more than memorizing the picture.

---

## 3. Flutter Applications (Client Layer)

The project has one Flutter app with two Flavors — a **Patient flavor** and a **Consultant flavor** — both built with Clean Architecture and BLoC. As a client, Flutter's responsibilities are:

- UI and user interaction
- Authentication flows (login, token storage, refresh)
- Calling the backend API
- Displaying appointments, chat, and notifications
- Initiating WebRTC calls
- Payment UI (collecting card details via Stripe's client SDK, never touching the secret key)

> **The one rule that matters most here: Flutter must never contain sensitive business rules.** The client can be wrong, outdated, or tampered with — so it should never be trusted to make decisions that affect data integrity or security.

**Wrong (Flutter decides):**
```
Flutter sees "slot looks free" -> assumes it can book it directly
```

**Correct (Backend decides):**
```
Flutter
  |
POST /appointments
  |
Backend: check availability, check conflicts, create appointment
  |
Response: confirmed or rejected
```

This directly matches the booking concurrency rules already locked in the Requirements Document and ERD — the backend, not the client, is the single source of truth for whether a slot is actually available.

> **Offline caching — scoped to one screen, not the whole app.** The app has no general offline-first requirement (video calls, chat, and live availability are inherently online-only), but the "My Appointments" list is an explicit exception: the last successfully fetched `GET /appointments` response is cached locally (Hive — lightweight enough for a flat list, no need for a full local SQL database like `drift`) so the screen isn't empty the moment connectivity drops. Implemented as a cache-aside pattern inside the `AppointmentRepository` (Data layer) — the Domain layer and BLoC never know caching exists:
> ```
> GET /appointments succeeds → overwrite the Hive cache + timestamp, return fresh data
> GET /appointments fails (no network) → read from Hive cache, return it with isStale = true + cachedAt
> ```
> **The same "backend decides, client displays" rule above still applies to cached data — it's shown, never acted on.** A stale cached appointment can be displayed (with a "last updated X ago" banner), but actions like *Join Call* or *Cancel* always require a fresh network check first; the client never lets a user act on data it can't currently verify against the backend. No other screen (chat, availability, earnings) gets this treatment — extending offline caching beyond this one screen without a concrete reason would be the same kind of premature complexity already rejected elsewhere in this document (Section 15).

> **Why one app with Flavors instead of two separate apps?** Both flavors share the same Clean Architecture codebase (domain, data, BLoC, SignalR client, API clients, models). The only difference is the entry point (`main_patient.dart` vs `main_consultant.dart`) and the presentation layer (screens, navigation). This eliminates code duplication, simplifies maintenance, and speeds up the MVP. Each flavor is built as a separate binary with its own `applicationId` and icon, so the stores treat them as distinct apps even though they share a single codebase.

---

## 3.5. Native SDK Layer (Kotlin / Swift)

While Flutter owns the UI and business logic, the Telehealth app requires platform-native capabilities that Dart cannot access directly. This is not a separate app — it's a **native plugin layer** inside the same Flutter project, communicating via Platform Channels.

```
Flutter (Dart)
    │
    ├── MethodChannel / EventChannel
    │
    ├── Android (Kotlin)
    │   ├── WebRTC media pipeline (Camera2 API)
    │   ├── Android Keystore (hardware-backed encryption keys)
    │   └── ConnectionService (background call handling)
    │
    └── iOS (Swift)
        ├── WebRTC media pipeline (AVFoundation)
        ├── Secure Enclave (hardware-backed encryption keys)
        └── CallKit (incoming call UI integration)
```

### Why not pure Flutter?

| Capability | Flutter Limitation | Native Solution |
|---|---|---|
| **Hardware video codecs** | `flutter_webrtc` uses software fallback for some codecs | Native Camera2/AVFoundation + hardware encoder |
| **Hardware-backed encryption** | `flutter_secure_storage` wraps Keychain/Keystore but doesn't expose key generation | Native Keystore/Secure Enclave APIs for AES key generation |
| **Background call UI** | Cannot show system-level incoming call screen | CallKit (iOS) / ConnectionService (Android) |
| **Echo cancellation tuning** | Limited control | Native WebRTC audio processing APIs |

### Communication Model

```
Flutter BLoC / UseCase
    │
    ▼
Domain Interface (Dart)
    │
    ├── IWebRTCNativeService
    ├── ISecureStorageNativeService
    └── ICallKitNativeService
    │
    ▼
Data Implementation (Dart)
    │
    ├── MethodChannel.invokeMethod()
    └── EventChannel.receiveBroadcastStream()
    │
    ▼
Native Plugin (Kotlin / Swift)
    │
    ├── WebRTC native library
    ├── Android Keystore / iOS Keychain
    └── OS Telephony Framework
```

**Critical rule:** Native code is a **capability provider**, not a decision maker. All business logic (when to start a call, what to encrypt, when to show incoming call UI) lives in Flutter's Domain Layer. Native code only executes what Flutter asks it to do.

---

## 4. Backend Services (Application Layer)

The backend is **six services behind one gateway** (README §1.1). Each service owns its data, exposes its own API, and is internally structured with Clean Architecture (Domain / Application / Infrastructure / API) and CQRS/MediatR. MediatR is an *in-process* tool for a service's own handlers; it is never used to talk to another service.

| Service | Owns | Main responsibilities |
|---|---|---|
| **Identity** | Users, refresh/reset tokens, failed logins | Registration, login, refresh rotation + reuse detection, email verification, password reset/change, lockout, JWT issuing (RS256 + JWKS), auth emails |
| **Profiles** | Consultant and patient profiles | Profile CRUD, consultant search, `IsVerified`, `Country`, `TimeZoneId`, admin verification |
| **Scheduling** | Availability, appointments, consultations | Availability, booking (filtered unique indexes), cancellation, JoinCall arrival/start, no-show detection, `PendingPayment` expiry + reconciliation |
| **Payments** | Payments, payout ledger, webhook events, consultant payment accounts | `IPaymentProvider` (Stripe/Regional), webhooks, refunds, payouts, earnings, admin ledger settlement, consultation price |
| **Communication** | Chat, notifications, device tokens | SignalR hub (chat, WebRTC signaling, real-time notifications), FCM push, notification creation |
| **AI** | AI jobs, AI summaries | Symptom check, doctor recommendation, summarization pipeline (`IAIService`) |

**Repository layout (each service is a small solution built from the same template):**

```
src/
├── gateway/                       (YARP)
├── services/
│   ├── identity/        Identity.Domain · .Application · .Infrastructure · .Api
│   ├── profiles/        ...
│   ├── scheduling/      ...
│   ├── payments/        ...
│   ├── communication/   ...
│   └── ai/              ...
└── building-blocks/
    ├── Contracts/       event + DTO definitions only (no business logic)
    └── Messaging/       outbox relay, inbox helper, correlation-ID propagation
```

The single-solution scaffold written earlier (Domain / Application / Infrastructure / Api) becomes the template for each service; its entities are redistributed according to the ownership table in `ERD_complete.md` (v1.8).

---

## 4.5. Service Communication — Sync, Async, Outbox/Inbox, Replicas

This section replaces the old "Module Communication" rules (`Send()` vs `Publish()`, no broker). Those rules assumed one process and one database; neither holds any more.

**When a call is synchronous vs asynchronous**

| Use | Mechanism | Examples |
|---|---|---|
| The caller needs the answer *now* to respond to the user | Internal HTTP (`/internal/*`, never routed by the Gateway, service-token authenticated) | Scheduling → Payments "create or get payment" (returns the client secret); Communication → Scheduling `JoinCall`; AI → Communication "fetch chat messages for this consultation" |
| Something happened and others may react | Event through the broker | `PaymentSucceeded`, `AppointmentConfirmed`, `ConsultationCompleted`, `ConsultantProfileChanged` |

**Outbox + Inbox (at-least-once delivery, idempotent effect)**

```mermaid
sequenceDiagram
    participant A as Publishing service
    participant DBA as Its database
    participant R as Outbox relay (inside the same service)
    participant B as Broker
    participant C as Consuming service
    participant DBB as Its database

    A->>DBA: BEGIN TX — state change + INSERT outbox row
    A->>DBA: COMMIT
    R->>DBA: poll unsent outbox rows
    R->>B: publish (MessageId, CorrelationId)
    R->>DBA: mark row sent
    B->>C: deliver (at-least-once)
    C->>DBB: BEGIN TX — INSERT inbox(MessageId)
    alt MessageId already processed
        DBB-->>C: unique violation → skip
    else first delivery
        C->>DBB: apply the effect
    end
    C->>DBB: COMMIT
    C-->>B: ack
```

- **The event cannot be lost once the state change commits** (same transaction as the outbox row), and **a redelivered event cannot apply twice** (inbox unique `MessageId`, written in the same transaction as the effect). This is the mechanism behind every former "single transaction" in the earlier design.
- **Ordering is not guaranteed globally.** Events carry a version or `OccurredAt`; consumers that maintain replicas ignore anything older than what they already hold.
- **Failures:** retry with backoff, then a dead-letter queue. Alert on the *age* of the oldest unsent outbox row and of the DLQ, not only on counts.
- **No distributed transactions (no 2PC/MSDTC).** Multi-service workflows are sagas with compensating actions (README §1.1: booking, cancellation/refund, no-show, completion → AI, orphaned-payment compensation).

**Local replicas (read models used only for gating)**

- `Scheduling.ConsultantSnapshot` — `IsVerified`, `TimeZoneId`, `Country` (from Profiles events) and `PaymentAccountReady` (from Payments events), so booking never calls two other services per request.
- `Communication.AppointmentAccess` — participants and status (from Scheduling events), so authorizing a chat message never needs a cross-service call.
- A replica is **never the source of truth**: it can gate or reject, but the owning service makes the final decision. Each replica must be rebuildable (an internal "dump current state" endpoint or a replay) for new deployments and recovery.

**Trade-off stated plainly:** replicas and sagas mean short windows of inconsistency (for example a payment recorded as paid while the appointment is still `PendingPayment`). They are handled with reconciliation jobs and explicit UI states ("confirming payment"), not hidden.

---

## 5. Databases (One per Service)

There is no single "primary database" any more. Each service owns a separate SQL Server database with its **own login**, and no service queries another service's tables or joins across databases.

| Database | Tables (see `ERD_complete.md` v1.8) |
|---|---|
| `identity` | Users, RefreshTokens, PasswordResetTokens, FailedLoginAttempts, outbox/inbox |
| `profiles` | ConsultantProfiles, PatientProfiles, outbox/inbox |
| `scheduling` | AvailabilitySlots, Appointments, Consultations, ConsultantSnapshot, outbox/inbox |
| `payments` | Payments, PayoutLedgerEntries, StripeWebhookEvents, ConsultantPaymentAccounts, outbox/inbox |
| `communication` | ChatMessages, Notifications, UserDeviceTokens, AppointmentAccess, outbox/inbox |
| `ai` | AIJobs, AISummaries, outbox/inbox |

- Foreign keys that cross a service boundary are **plain IDs without constraints**; integrity comes from events and from the owning service.
- Each service owns its own EF Core migrations and deploys them independently.
- For v1 all six databases can live on one SQL Server instance (separate logins keep the boundary honest); moving a database to its own instance later is a connection-string change.
- Reports or screens that need data from several services use API composition at the Gateway, not cross-database queries.

---

## 6. Redis — Optional in v1

> 🔁 Still optional in v1. If added, it is a per-service cache and the SignalR backplane for the Communication service only — never a shared data store between services.

**Redis is not a replacement for SQL Server.** It serves a different purpose: fast, ephemeral data. In this project it would be used for two things:

- **Caching** — e.g. consultant availability lookups, so not every request hits SQL Server directly.
- **SignalR backplane** — needed only if the API scales to more than one instance, so real-time messages reach users connected to a different server instance.

```
            ┌── API #1
Flutter ────┼── API #2
            └── API #3
```

> Since v1 runs each service as a single instance, Redis is deliberately deferred rather than added "because production systems have it." This is a documented decision, not an oversight — see the Requirements Document, Section 8 ("Decisions Made") and Section 6 ("Later — v2+").

---

## 7. Background Workers

> 🔁 Each worker runs inside the service that owns its data: no-show detection and `PendingPayment` expiry/reconciliation in Scheduling, the `AIJob` processor in AI, stale device-token cleanup in Communication, and an outbox relay in every service.

Not everything the API does should happen synchronously inside an HTTP request. The clearest example in this system is generating an AI consultation summary — a slow, unreliable, external-dependency call that should never block a client waiting on a response.

**What NOT to do:**
```
POST /consultations/{id}/complete
  |
Call AI -> wait 10 seconds -> generate summary -> return response   (BAD design)
```

**What the system actually does instead:**
```
API
  |
Create AIJob (Status = Pending)
  |
Return success immediately
  |
Hosted BackgroundService picks up the job asynchronously
  |
Process, retry on failure, persist result, notify
```

---

## 8. AI Job — Why the Pipeline is Designed This Way

> 🔁 Lives in the **AI service**. The job is created when AI consumes `ConsultationCompleted` (Outbox/Inbox) instead of inside the completion transaction — README §3.5. Claim, retry, and the summary-plus-completion transaction are unchanged and local to AI.

The ERD already has an **AIJob** entity, which means the system was designed from the start to treat AI processing as its own asynchronous unit of work, not something bolted onto a controller:

```
Consultation Completed
        ↓
     AIJob (Status = Pending)
        ↓
  Hosted BackgroundService
        ↓
      IAIService
        ↓
     AI Provider (OpenAI)
        ↓
   Structured Output (validated)
        ↓
     AISummary persisted
```

This is a deliberately better design than a naive **Controller → OpenAI** call, because it survives provider slowness, transient failures, and — thanks to the `ProcessingStartedAt` stuck-job recovery logic already defined in the Requirements Document — even a server restart mid-job.

---

## 9. AI Service — The Abstraction Layer

> 🔁 `IAIService` and the provider live **inside the AI service only**; no other service knows which LLM is used.

The Application layer never talks to OpenAI directly. It talks to an interface:

```
IAIService
    │
    ├── OpenAIService           (v1 implementation)
    └── <FutureProviderService>  (swap-in later, e.g. Azure OpenAI)
```

The rest of the application only ever calls something like `GenerateSummary(...)` — it has no idea whether that's backed by OpenAI, Azure OpenAI, or anything else. This is exactly the `IAIService` → `Microsoft.Extensions.AI` → `OpenAI` chain already locked in as a v1 decision, and it's what gives the system the flexibility to change AI providers later without touching business logic.

---

## 10. Payments — `IPaymentProvider` Abstraction (Stripe + Regional)

> 🔁 Owned entirely by the **Payments service**, including `ConsultantPaymentAccounts` and webhook handling. Scheduling never calls Stripe or the regional gateway; it asks Payments, and learns the outcome through `PaymentSucceeded` / `PaymentFailed`.

> **⚠️ Revised (README v19):** the original version of this section assumed Stripe handles every payment. It can't — **Stripe Connect does not support payouts to Egypt**, and this platform's actual launch market is Egypt + the Arab world first. The API talks to an abstraction, not to Stripe directly, exactly the same pattern already used for `IAIService` — swap the concrete provider without touching business logic.

```
Flutter
  |
ASP.NET Core
  |
IPaymentProvider (abstraction)
  |
  ├── ConsultantProfile.Country is Stripe-supported (Saudi Arabia, UAE, ...)
  │       → StripeConnectPaymentProvider
  │
  └── ConsultantProfile.Country is Stripe-unsupported (Egypt, ...)
          → RegionalPaymentProvider (Paymob / PayTabs — exact choice is an implementation
            detail to confirm against each provider's actual API before building)
```

Flutter never handles either provider's secret key. The backend creates the payment intent/charge and returns only what the client needs to complete payment on its side. **Both providers' webhooks close the loop the same way — payment confirmation is never trusted from the client, regardless of which provider processed it:**

```
Stripe OR Regional Gateway
  |
Webhook (provider-specific event name)
  |
ASP.NET Core
  |
Update Payment.Status = Paid + Appointment.Status = Confirmed
```

**Where the two paths genuinely diverge — payout, not payment collection:**

```
Stripe path:                              Regional path:
Payment confirmed                         Payment confirmed
  |                                          |
Consultant's Stripe Connect balance       PayoutLedgerEntry created (Pending)
  |                                          |
Automatic weekly transfer                 Admin reviews + bank-transfers manually
(Stripe handles this entirely)              |
                                           Admin marks PayoutLedgerEntry as Paid
                                           (Admin Dashboard, Section 10.1)
```

> This is the same rule already established in the Requirements Document: **the system never trusts the Flutter client's claim that a payment succeeded** — only the provider's webhook is treated as the source of truth for payment confirmation. The same principle applies to refunds: the API initiates the refund synchronously during cancellation, but the final confirmation comes via webhook (Stripe path) or the regional gateway's equivalent mechanism (Regional path — must be verified against that gateway's actual refund API before implementation, since not every regional gateway supports automated refunds the way Stripe does).

**Refund flow (v1) — same policy, provider-aware execution:**
- Cancellations >24h before appointment → automatic full refund via the appointment's provider
- Cancellations <24h → no refund, payment kept
- `Payment.RefundStatus` tracks: `None` → `Pending` (initiated) → `Succeeded` (webhook confirmed) / `Failed` (rare)
- Earnings calculation excludes refunded payments, computed in `Payment.Currency` directly — never converted to USD before applying the 80/20 split (README §3.3.1)
- A refunded `Payment` on the Regional path must not leave a `Pending` `PayoutLedgerEntry` behind — the refund handler must reverse/cancel it in the same transaction

### 10.1 Admin Dashboard — Elevated to v1.5 (Angular, separate project)

The Regional payout path above has no automated settlement — something has to review pending `PayoutLedgerEntries` and confirm when a bank transfer has actually happened. That "something" is a minimal Admin Dashboard, which is why it's no longer purely a v2 deferral (Section 15 still defers the *full* admin suite — analytics, reporting, user management — this is strictly the minimum to make Section 10's Regional path operable):

- View pending `PayoutLedgerEntries`, grouped by consultant
- Mark a batch as settled after the admin performs the transfer outside the system
- Manual `ConsultantProfile.IsVerified` toggle (already a v1 requirement with no UI until now)
- **Stack: Angular** — a separate project/repo from the Flutter apps and the backend services, talking to the same API Contract **through the Gateway** (no admin-specific backend fork; its admin endpoints are served by Payments and Profiles)

---

## 10.5. Email Service (SendGrid / AWS SES)

> 🔁 Used by the **Identity service** for verification and reset emails, so raw tokens never cross a service boundary or sit in an outbox row. Notification emails, if ever added, belong to Communication.

The system requires transactional email for two security-critical flows:
- **Email Verification** — sent automatically on registration
- **Password Reset** — sent on request via `/auth/forgot-password`

```
ASP.NET Core
      |
      ▼
Email Service (SendGrid / AWS SES / Mailgun)
      |
      ├── Verification emails
      └── Password reset emails
```

**Design principles:**
- The backend never trusts email delivery status for security decisions. Token expiry is time-based (1h for reset, 24h for verification), not delivery-status-based.
- Email sending is **fire-and-forget** from the API's perspective — failures are logged but don't block the HTTP response (the user already got their 201/200 response before email sending completes).
- In v1, email sending can be synchronous within the request (simplest) or queued via the same `BackgroundService` pattern used for AI jobs. The decision is an implementation detail; the architecture supports either.

---

## 11. WebRTC — A Fundamentally Different Kind of Connection

> 🔁 Signaling is served by the **Communication service's hub**. `JoinCall` calls Scheduling synchronously because it writes the arrival timestamps and may start the call; media still never touches any service.

This part deserves special attention because it breaks the usual client-server-client pattern. The actual audio/video media must **not** flow through any backend service or the Gateway:

**Wrong (inefficient — API becomes a media relay):**
```
Flutter -> ASP.NET Core -> Flutter
```

**Correct (peer-to-peer media, backend only brokers the handshake):**
```
Patient device (Patient flavor)
       ↕
     WebRTC
       ↕
Consultant device (Consultant flavor)
```

The backend's role in a call is limited to:

- Signaling (exchanging Offer / Answer / ICE Candidates)
- Authentication & Authorization (only appointment participants may join)
- Call lifecycle events (started, ended, no-show, etc.)

```
Flutter
  |
SignalR / Signaling
  |
ASP.NET Core
  |
Exchange SDP / ICE
  |
Direct WebRTC connection (STUN, or TURN as fallback)
```

---

## 12. SignalR — Real-Time Delivery

> 🔁 The hub lives in the **Communication service**. Chat authorization uses the local `AppointmentAccess` replica, and persistence goes to the `communication` database.

SignalR is the backbone for both chat and WebRTC signaling. For a chat message specifically:

```
Patient
  |
SignalR
  |
ASP.NET Core
  |
Consultant
```

When the patient sends *"Hello Doctor"*, the server **persists first, then notifies** — never the reverse:

```
Patient
  |
SignalR
  |
ASP.NET Core
  |
Save message -> SQL Server (commit)
  |
Broadcast in real time -> Consultant
```

> **SQL Server is the persistence layer; SignalR is the real-time delivery layer.** This distinction matters — losing the SignalR connection should never mean losing the message, because the database write is committed before the broadcast is attempted. If the broadcast fails, the message is still safely stored and will be delivered on reconnect or via the notification history.

---

## 13. Notifications

> 🔁 **Communication** consumes domain events and creates notifications (persist first, then deliver). Other services publish events; they never create notifications directly.

There are two notification channels, serving different purposes:

- **In-app (v1):** SignalR → Flutter, delivered while the app is open.
- **Push (v2):** Firebase Cloud Messaging, delivered even when the app is closed.

```
Appointment confirmed
       ↓
Notification record (persisted)
       ↓
Push notification (v2, via FCM)
```

The `Notifications` table is the persistent history of what happened; the delivery channel (SignalR now, FCM later) is just how the person finds out about it. Keeping these separate means adding push notifications later doesn't require changing how notifications are generated or stored.

---

## 14. What Actually Belongs in an Architecture Diagram?

An architecture diagram answers one question: **"what is the system made of?"** — not "what are all its tables and classes?" That's a different, more detailed diagram (ERD / Component / Class design).

| Belongs in Architecture Diagram | Belongs in ERD / Component / Class Design instead |
|---|---|
| Client | Appointment |
| API | PatientProfile |
| Database | AIJob |
| Cache | Payment |
| Background Worker | (any individual table or class) |
| AI Provider | |
| Payment Provider | |
| Realtime layer | |

---

## 15. What This Diagram Deliberately Leaves Out

Microservices, a message broker, and an API gateway are now **in scope** (README §1.1). What remains out of scope for v1, and why:

- **Kubernetes / service mesh.** Docker Compose is enough for six services at this scale; orchestration is added when there is an operational need, not for the résumé line.
- **Kafka / event-streaming platforms.** RabbitMQ covers the needs here (work queues, fan-out events). Nothing requires long-term event replay.
- **Event sourcing and separate read databases.** CQRS here means command/query handlers inside a service; there is no separate read store.
- **Multiple database engines.** SQL Server for every service in v1; polyglot persistence needs a demonstrated reason.
- **Distributed transactions (2PC / MSDTC).** Never. Sagas with compensation only.
- **More than six services.** Splitting further (for example, a separate Notifications or Search service) needs evidence, not symmetry.
- **Multi-region deployment, active-active databases.**
- **A shared database "for convenience".** The boundary is the point of this architecture; a shared schema would be a distributed monolith.

---

## 16. Authentication & Authorization — Token Flow

The Requirements Document already says Flutter handles login/token storage/refresh, and the API handles authentication/authorization — but it's worth making the actual token flow explicit, especially since `RefreshTokens` already exists in the ERD:

```
Flutter
   │
   │ Access Token (JWT, 15min)
   ▼
ASP.NET Core
   │
   ├── JWT Authentication
   └── Authorization / RBAC (role + resource-ownership checks)
```

```
Flutter
   │
   │ Refresh Token (7 days, stored in Secure Storage)
   ▼
Auth Endpoint
   │
   ▼
Token Rotation + Reuse Detection
   │
   ├── Hash incoming token (SHA256) → compare against TokenHash
   ├── Generate new token → hash → store
   ├── Revoke old token (record ReplacedByTokenId, RevocationReason)
   └── Reuse Detection: if revoked token is used → delete entire family
```

**Security layers:**
- **Token hashing** — raw refresh token never touches the database; only `SHA256(Token)` is stored.
- **Rotation** — every refresh produces a new token and invalidates the old one. This limits the window of opportunity if a token is stolen.
- **Reuse detection** — if an attacker uses a stolen token *after* the legitimate user has already rotated it, the system detects this (the token is now marked revoked) and deletes **all** tokens in that family. Both attacker and legitimate user are forced to re-login — the legitimate user will notice and can secure their account.
- **Family binding** — all tokens from the same initial login share a `FamilyId`, enabling the nuclear option above.

🔁 **The Identity service is the auth server** (still in-house; no external identity provider). It signs access tokens with an asymmetric key (RS256) and publishes a JWKS endpoint; the Gateway and every service validate tokens **offline** against the published public keys. Key rotation means publishing the new key alongside the old one for one token lifetime. The earlier HS256 shared secret is retired: it would have to be copied into every service, and any compromised service could then mint valid tokens for any user. Refresh-token rotation and reuse detection are unchanged and live entirely inside Identity.

---

## 16.5. Security Architecture — Defense in Depth

The security design follows a layered approach, consistent with the Security Deep-Dive document:

```
┌─────────────────────────────────────────────┐
│  Layer 1: Endpoint Rate Limiting            │
│  (.NET Rate Limiter — per-IP)               │
├─────────────────────────────────────────────┤
│  Layer 2: Account Lockout                   │
│  (ASP.NET Core Identity — 5 fails/15min)    │
├─────────────────────────────────────────────┤
│  Layer 3: Progressive Delays                │
│  (Custom middleware — slows brute-force)    │
├─────────────────────────────────────────────┤
│  Layer 4: Anti-Enumeration                  │
│  (Same response regardless of existence)    │
├─────────────────────────────────────────────┤
│  Layer 5: Token Security                    │
│  (Hash-only storage, rotation, reuse det.)  │
└─────────────────────────────────────────────┘
```

**Key architectural decisions:**
- **No secrets in client** — Flutter never sees Stripe secret key, refresh token raw values, or password hashes.
- **Hash-only persistence** — refresh tokens, reset tokens, and verification tokens are all stored as `SHA256` hashes only. If the database is compromised, the attacker gets hashes, not usable tokens.
- **Generic error responses** — `401 Unauthorized` is identical whether the password is wrong, the account is locked, or the email doesn't exist. This prevents user enumeration and credential stuffing reconnaissance.
- **Transaction safety** — any security-critical multi-write operation (password change + session invalidation, reset + token consumption + session kill) happens in a single database transaction.

---

## 17. Observability (v1 Baseline)

> 🔁 In a distributed system this is a v1 requirement, not a nice-to-have: a correlation ID on every HTTP request and every message, OpenTelemetry traces across Gateway → services → broker, structured logs that carry the correlation ID, per-service health checks, and alerts on outbox/DLQ age.

If the goal is learning patterns that transfer to real production work, this is arguably the most valuable addition — and the easiest to skip by accident:

```
ASP.NET Core
      │
      ├── Structured Logging
      ├── Health Checks
      ├── Metrics
      └── Error Tracking
```

This does **not** mean standing up Grafana + Prometheus + ELK in v1. A realistic v1 baseline is:

- ASP.NET Core's built-in structured logging
- Global exception handling middleware
- Health check endpoints (`/health`)
- A correlation ID per request (useful for tracing a request across the API → BackgroundService → AI pipeline)
- A hosted error-tracking service (e.g. Sentry or Application Insights) for anything beyond local logs

The concept mattering more than the specific tool is the point — the system should never be a black box once something goes wrong.

---

## 18. Notification Channel Abstraction (v1: SignalR + FCM)

> 🔁 Implemented inside the **Communication service**.

Notifications in v1 use **both** channels — not one or the other. The abstraction was designed from the start to support multiple channels:

```
INotificationService
       │
       ├── InApp   (v1 — SignalR, real-time when app is open)
       ├── Push    (v1 — FCM, background/closed app delivery)
       ├── Email   (v2+)
       └── SMS     (v2+)
```

**Why both in v1:**
- **SignalR** delivers instantly when the app is open (chat messages, call events).
- **FCM** delivers when the app is backgrounded or killed (incoming call alerts, appointment reminders, booking confirmations).
- A Telehealth app where the patient misses a call because the app was closed is a **critical failure**, not a UX inconvenience.

**Implementation:**
- `NotificationCreatedDomainEvent` is raised after the `Notification` entity is persisted.
- `InAppNotificationHandler` reacts: sends via SignalR if the user is connected.
- `PushNotificationHandler` reacts: sends via FCM to all registered device tokens for that user.
- Both handlers are independent — one failing does not block the other.

**Native layer responsibility:**
- FCM messages are received by the native layer (Kotlin/Swift) when the app is backgrounded.
- `type: "incoming_call"` → trigger CallKit/ConnectionService immediately.
- `type: "appointment_reminder"` → show standard system notification.
- When the user taps the notification, the app launches and Flutter handles deep-linking.

**Device token lifecycle:**
- Token obtained from `FirebaseMessaging.instance.getToken()` → sent to backend via `POST /notifications/device-token`.
- Token stored in `UserDeviceTokens` (unique per user + platform, multiple devices supported).
- Token removed on logout via `DELETE /notifications/device-token`.
- Tokens are refreshed periodically by FCM; Flutter re-registers the new token automatically.

---

## 19. Storage (Object/File Storage) — Explicitly Deferred

The Requirements Document already defers `MedicalRecords` and `Attachments` to v2, so file/object storage should **not** be added to the v1 architecture just for completeness. Adding infrastructure ahead of an actual requirement is exactly the kind of premature complexity Section 15 already warns against.

For reference, once v2 needs it:
```
ASP.NET Core
      │
      ▼
Object Storage
      │
      ├── Medical Documents
      ├── Attachments
      └── Images
```
This is documented here only so the shape is known in advance — it is **not** part of the v1 diagram.

---

## 20. Message Broker — Core Component (Outbox/Inbox)

Earlier versions called a queue "a future evolution path, not a v1 component". With six services that is no longer true: asynchronous events are how services react to each other.

- **Broker:** RabbitMQ. Each publishing service owns a topic exchange; each consuming service owns its queues, each with a dead-letter queue.
- **Library:** not chosen yet. Verify MassTransit's current licensing before committing; Wolverine and Rebus are alternatives, and a hand-written outbox relay is a valid learning exercise. Whatever is chosen must provide: transactional outbox, inbox/deduplication, retry with backoff, dead-lettering, and correlation-ID propagation.
- **Contracts:** event types live in `building-blocks/Contracts`. Changes are **additive only** (new optional fields); a breaking change means a new event name/version published alongside the old one until all consumers move.
- **Delivery semantics:** at-least-once everywhere; consumers are idempotent (Section 4.5).
- **Testing:** integration tests run against real RabbitMQ and SQL Server containers; consumer-driven contract tests are a later hardening step.

---

## 21. Deployment Architecture (Separate from Logical Architecture)

```mermaid
flowchart LR
  NET["Internet / NAT / Firewalls"] --> GW["API Gateway :443"]
  subgraph compose["Docker Compose network (internal)"]
    GW --> ID["identity"]
    GW --> PR["profiles"]
    GW --> SC["scheduling"]
    GW --> PY["payments"]
    GW --> CM["communication"]
    GW --> AI["ai"]
    SQL[("SQL Server<br/>6 databases · 6 logins")]
    RMQ[("RabbitMQ")]
    ID --- SQL
    PR --- SQL
    SC --- SQL
    PY --- SQL
    CM --- SQL
    AI --- SQL
    ID -. events .- RMQ
    PR -. events .- RMQ
    SC -. events .- RMQ
    PY -. events .- RMQ
    CM -. events .- RMQ
    AI -. events .- RMQ
  end
  OBS["OpenTelemetry collector + trace/log backend"]
  GW -.-> OBS
  PY --> PSP["Stripe / regional gateway"]
  AI --> LLM["LLM provider"]
  CM --> FCM["Firebase FCM"]
  PF["Mobile apps"] <-. "WebRTC media (P2P, STUN/TURN)" .-> PF2["Mobile apps"]
```

- **Only the Gateway is reachable from outside.** `/internal/*` routes and every database/broker port are internal to the Compose network.
- **Environments** (Development / Staging / Production) run the same topology as separate, unconnected deployments with their own databases and broker.
- **Redis** is still optional (Section 6); **Kubernetes** is still out of scope (Section 15).
- **Webhooks** (Stripe, regional gateway) enter through the Gateway and are routed to Payments; the signature is verified by Payments, not by the Gateway.

---

## 22. WebRTC — STUN vs. TURN, Made Explicit

The original diagram already showed STUN/TURN correctly, but it's worth stating the distinction plainly since it's easy to gloss over:

```
                WebRTC
               /      \
             STUN     TURN
              │         │
              └── Media ┘
```

- **STUN** — used first, attempts to establish a **direct peer-to-peer** connection by discovering each client's public-facing address (NAT traversal).
- **TURN** — only used as a **fallback** when a direct P2P connection isn't possible (e.g. restrictive NAT/firewall on one side); traffic is relayed through the TURN server instead of going directly between clients.

In both cases, ASP.NET Core never carries the audio/video itself — its only role stays signaling (exchanging the offer/answer/ICE candidates so the two clients can find each other), consistent with Section 11.

---

## 23. Trade-offs Accepted and How They Are Mitigated

The previous version of this section rated the monolith design. That rating no longer applies. These are the costs of the microservices decision and the mitigation for each:

| Trade-off | Mitigation |
|---|---|
| Short inconsistency windows (payment paid, appointment still `PendingPayment`) | Reconciliation job in Scheduling; expiry job checks payment status first; UI shows a "confirming payment" state |
| Lost or duplicated messages | Transactional Outbox + idempotent Inbox; dead-letter queues; alerts on message age |
| Harder debugging across services | Correlation ID everywhere + OpenTelemetry tracing (Section 17) |
| Hot-path cross-service reads | Local replicas used only for gating (Section 4.5) |
| Contract drift between services | Shared `Contracts` package, additive-only changes, contract tests later |
| Slower local development and testing | Docker Compose for the whole stack; containerized integration tests per service |
| Operational overhead | Capped at six services, Compose only, no Kubernetes (Section 15) |
| Booking now depends on Payments being up | `503` instead of a half-created payment; the idempotent retry resumes cleanly |

---

**Next in the System Design series:**
