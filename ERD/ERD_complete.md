# Telehealth Platform — Entity Relationship Diagram

**Version:** v1.8 — **split into six per-service databases** (Identity, Profiles, Scheduling, Payments, Communication, AI): cross-service foreign keys replaced by plain IDs, replica tables added (`CONSULTANT_SNAPSHOT`, `APPOINTMENT_ACCESS`), Stripe Connect fields moved to `CONSULTANT_PAYMENT_ACCOUNTS`, `AI_JOBS.AppointmentId` added, shared outbox/inbox tables. Previously (v1.7): `Consultations.StartedAt` now means both participants joined.

> **Microservices (v1.8).** The single ERD is split into six databases, one per service (README §1.1). Inside a service, relationships and foreign keys work as before. **Across services there are no foreign keys:** a column such as `UserId "ref Identity.Users"` is a plain ID owned and validated by the other service, kept consistent through events. Every service database also contains the shared `OUTBOX_MESSAGES` / `INBOX_MESSAGES` tables shown at the end.

### 1. Identity database

```mermaid
erDiagram
    USERS ||--o{ REFRESH_TOKENS : has
    USERS ||--o{ PASSWORD_RESET_TOKENS : requests

    USERS {
        guid Id PK
        string Name
        string Email UK
        string PasswordHash
        string Role "Patient | Consultant | Admin"
        bool EmailConfirmed
        string EmailVerificationTokenHash
        datetime EmailVerificationSentAt
        datetime CreatedAt
    }

    REFRESH_TOKENS {
        guid Id PK
        guid UserId FK
        string TokenHash UK
        string FamilyId
        guid ReplacedByTokenId FK
        datetime ExpiresAt
        datetime CreatedAt
        datetime RevokedAt
        string RevocationReason
        string RequestIpAddress
        string UserAgent
    }

    PASSWORD_RESET_TOKENS {
        guid Id PK
        guid UserId FK
        string TokenHash UK
        datetime ExpiresAt
        datetime CreatedAt
        datetime UsedAt
        string RequestIpAddress
        string UserAgent
        bool IsUsed
    }

    FAILED_LOGIN_ATTEMPTS {
        guid Id PK
        string EmailAttempted "may not match any user, so no FK"
        string IpAddress
        string UserAgent
        datetime AttemptedAt
        bool WasSuccessful
    }
```

### 2. Profiles database

```mermaid
erDiagram
    CONSULTANT_PROFILES {
        guid Id PK
        guid UserId UK "ref Identity.Users"
        string Specialty
        string Bio
        string TimeZoneId
        string Country
        bool IsVerified
        string ProfileImageUrl
    }

    PATIENT_PROFILES {
        guid Id PK
        guid UserId UK "ref Identity.Users"
        int HeightCm
        decimal WeightKg
        string BloodType
        string SmokingStatus
        json Allergies
        json ChronicConditions
        json CurrentMedications
        string ContactDetails
    }
```

### 3. Scheduling database

```mermaid
erDiagram
    APPOINTMENTS ||--o| CONSULTATIONS : produces

    AVAILABILITY_SLOTS {
        guid Id PK
        guid ConsultantId "ref Identity.Users"
        int DayOfWeek
        time StartTimeUtc
        time EndTimeUtc
    }

    APPOINTMENTS {
        guid Id PK
        guid PatientId "ref Identity.Users"
        guid ConsultantId "ref Identity.Users"
        datetime ScheduledStartUtc
        string Status
        string CancellationReason
        datetime CancelledAt
        string IdempotencyKey UK
    }

    CONSULTATIONS {
        guid Id PK
        guid AppointmentId FK
        datetime StartedAt
        datetime EndedAt
        datetime PatientJoinedAt
        datetime ConsultantJoinedAt
        int DurationMinutes
        string Status
    }

    CONSULTANT_SNAPSHOT {
        guid ConsultantUserId PK "replica, fed by events"
        string TimeZoneId "from Profiles"
        string Country "from Profiles"
        bool IsVerified "from Profiles"
        bool PaymentAccountReady "from Payments"
        datetime UpdatedAt
    }
```

### 4. Payments database

```mermaid
erDiagram
    PAYMENTS ||--o| PAYOUT_LEDGER_ENTRIES : "owes (Regional provider only)"

    PAYMENTS {
        guid Id PK
        guid AppointmentId UK "ref Scheduling.Appointments"
        decimal Amount
        string Currency
        string Provider
        decimal ProviderFee
        decimal NetAmount
        string StripePaymentIntentId
        string StripeRefundId
        string IdempotencyKey UK
        string Status
        string RefundStatus
        datetime CreatedAt
        datetime PaidAt
        datetime RefundedAt
    }

    PAYOUT_LEDGER_ENTRIES {
        guid Id PK
        guid ConsultantId "ref Identity.Users"
        guid PaymentId FK
        decimal AmountOwed
        string Currency
        string Status
        datetime CreatedAt
        datetime SettledAt
        guid SettledByAdminUserId "ref Identity.Users"
    }

    CONSULTANT_PAYMENT_ACCOUNTS {
        guid Id PK
        guid ConsultantUserId UK "ref Identity.Users"
        string StripeConnectAccountId
        bool StripeOnboardingComplete
        datetime UpdatedAt
    }

    STRIPE_WEBHOOK_EVENTS {
        guid Id PK
        string StripeEventId UK
        string EventType
        datetime ReceivedAt
        datetime ProcessedAt
    }
```

### 5. Communication database

```mermaid
erDiagram
    APPOINTMENT_ACCESS ||--o{ CHAT_MESSAGES : authorizes

    APPOINTMENT_ACCESS {
        guid AppointmentId PK "replica, fed by Scheduling events"
        guid PatientUserId
        guid ConsultantUserId
        string Status
        datetime UpdatedAt
    }

    CHAT_MESSAGES {
        guid Id PK
        guid AppointmentId "ref Scheduling.Appointments"
        guid SenderId "ref Identity.Users"
        string Content "encrypted"
        string MessageType
        datetime SentAt
        datetime ReadAt
    }

    NOTIFICATIONS {
        guid Id PK
        guid UserId "ref Identity.Users"
        string Type
        json Data
        bool IsRead
        datetime ReadAt
        datetime CreatedAt
    }

    USER_DEVICE_TOKENS {
        guid Id PK
        guid UserId "ref Identity.Users"
        string Token UK
        string Platform
        datetime CreatedAt
        datetime LastUsedAt
    }
```

### 6. AI database

```mermaid
erDiagram
    AI_JOBS {
        guid Id PK
        guid ConsultationId UK "ref Scheduling.Consultations"
        guid AppointmentId "ref Scheduling.Appointments, needed to fetch chat"
        string Status
        datetime ProcessingStartedAt
        int RetryCount
        string Provider
        string PromptVersion
        string ErrorDetails
        datetime CreatedAt
    }

    AI_SUMMARIES {
        guid Id PK
        guid ConsultationId UK "ref Scheduling.Consultations"
        string ChiefComplaint
        json StructuredOutput
        datetime CreatedAt
    }
```

### Shared tables (present in every service database)

```mermaid
erDiagram
    OUTBOX_MESSAGES {
        guid Id PK
        string Type
        json Payload
        string CorrelationId
        datetime CreatedAt
        datetime PublishedAt "null until relayed to the broker"
    }

    INBOX_MESSAGES {
        guid MessageId PK "broker message id, dedup key"
        string Consumer
        datetime ProcessedAt
    }
```

---

## Security Entities (added v1.1)

### `Users` — Modified
- `Email` → added `UK` (unique constraint was implied, now explicit)
- `EmailConfirmed` → new. `false` at registration; `true` after email verification. Gate for booking/payment.
- `EmailVerificationTokenHash` → new. SHA256 hash of the raw verification token sent via email. Cleared after verification.
- `EmailVerificationSentAt` → new. Tracks when the last verification email was sent (rate-limiting + expiry check).

### `RefreshTokens` — Modified
- `TokenHash` → added `UK` (unique constraint, was implied).
- `FamilyId` → new. Groups all tokens produced by rotation from the same initial login. Enables "nuclear option" on reuse detection.
- `ReplacedByTokenId` → new. Self-referencing FK. Audit trail: which token replaced this one during rotation.
- `RevocationReason` → new. Enum: `ReplacedByRotation`, `PasswordChanged`, `UserLogout`, `ReuseDetected`, `AdminAction`.
- `RequestIpAddress` / `UserAgent` → new. Minimal fingerprinting for v1 audit trail.

### `PasswordResetTokens` — New
Same security pattern as `RefreshTokens`: raw token never stored; only `SHA256(Token)` is persisted.
- `TokenHash` → `UK`. SHA256 of the 256-bit cryptographically random raw token.
- `ExpiresAt` → 1 hour absolute from `CreatedAt`.
- `IsUsed` → single-use enforcement. Once `true`, token is permanently invalid.
- `UsedAt` → audit trail.
- `RequestIpAddress` / `UserAgent` → audit trail.

### `FailedLoginAttempts` — New
Audit-only table (not used for lockout logic — that is handled by ASP.NET Core Identity).
- `EmailAttempted` → the email string submitted (may not exist in `Users`).
- `IpAddress` / `UserAgent` / `AttemptedAt` / `WasSuccessful` → forensic data for v2 alerting rules.


---

### `PatientProfiles` — HealthProfile Value Object (added v1.3)

Replaced the v1.2 `HealthInfo` string field with a structured Value Object. This is an **owned entity** (not a separate table) — stored as JSON columns or via EF Core `OwnsOne` / `ToJson()`.

**Fields:**
- `HeightCm` → nullable int, validated range 50–300 cm
- `WeightKg` → nullable decimal, validated range 2–500 kg
- `BloodType` → enum: `Unknown`, `APositive`, `ANegative`, `BPositive`, `BNegative`, `ABPositive`, `ABNegative`, `OPositive`, `ONegative`
- `SmokingStatus` → enum: `Unknown`, `Never`, `Former`, `Current`
- `Allergies` → JSON array of strings (e.g., `["Penicillin", "Peanuts"]`)
- `ChronicConditions` → JSON array of strings (e.g., `["Hypertension", "Type 2 Diabetes"]`)
- `CurrentMedications` → JSON array of strings (e.g., `["Metformin 500mg", "Lisinopril 10mg"]`)

**Why not a string?**
- Enables validation (range checks, enum constraints)
- Enables querying ("find all patients with diabetes")
- Enables structured AI context for consultation summaries
- Enables clean Flutter form UI (separate fields, not a text blob)

**All fields are nullable** — patients are not required to provide health data, but when they do it must be structured and valid.


### `Consultations` — No-Show Detection Fields (added v1.4)

Added two nullable timestamp fields to support automatic no-show detection:

- `PatientJoinedAt` → set when the patient successfully calls `JoinCall` (SignalR hub method). Null if patient never joined.
- `ConsultantJoinedAt` → set when the consultant successfully calls `JoinCall`. Null if consultant never joined.
- `StartedAt` → set when **both** participants have joined (the call actually starts and transitions to `InProgress`). Null if the call never started — including when only one side ever showed up, which is exactly what lets the no-show conditions below distinguish Patient / Consultant / Mutual no-show. (Earlier wording said "first participant", which made the single-party cases unreachable.)

**No-show evaluation (BackgroundService, 15 minutes after `ScheduledStartUtc`):**
- `StartedAt IS NULL` + `PatientJoinedAt IS NULL` + `ConsultantJoinedAt HAS VALUE` → **Patient no-show**
- `StartedAt IS NULL` + `PatientJoinedAt HAS VALUE` + `ConsultantJoinedAt IS NULL` → **Consultant no-show**
- `StartedAt IS NULL` + both null → **Mutual no-show**

These fields enable the refund policy (§3.2.1) to be applied automatically without manual intervention.


### `UserDeviceTokens` — FCM Push Notification Tokens (added v1.5)

Stores Firebase Cloud Messaging (FCM) device tokens per user. Multiple devices per user are supported (e.g., phone + tablet).

- `Token` → the FCM device token obtained from `FirebaseMessaging.instance.getToken()`. `UK` constraint prevents duplicate tokens across users.
- `Platform` → `"android"` or `"ios"`. Used to route to the correct FCM API (Android vs iOS have different payload structures).
- `LastUsedAt` → updated when a push notification is successfully delivered to this token. Helps identify stale tokens for cleanup.
- **Token refresh:** FCM tokens can change (app reinstall, token rotation). Flutter detects the change via `onTokenRefresh` and re-registers via `POST /notifications/device-token`. The backend replaces the old token.
- **Cleanup:** A background job (v1 minimal — can be manual for now) removes tokens where `LastUsedAt < Now.AddMonths(-3)`.


### `ConsultantProfiles.Country` and `Payments.Provider` — added v1.6

Two small but load-bearing fields, added together because they're causally linked:

- `ConsultantProfiles.Country` → previously missing entirely from the ERD. Required at profile completion (alongside `TimeZoneId`). Determines which `IPaymentProvider` a consultant's appointments route through (README §3.3.1) — the platform launches in Egypt + the Arab world first, and **Stripe Connect does not support payouts to Egypt**, so a single global payment path was never actually workable.
- `Payments.Provider` → records which concrete provider processed a given payment (`Stripe` or `Regional`), set at the time the `Payment` is created based on the consultant's `Country`. This is what tells the system whether to expect a Stripe webhook or a regional-gateway webhook for a given payment, and whether a `PayoutLedgerEntries` row should exist for it.

### `PayoutLedgerEntries` — Manual Payout Tracking (added v1.6)

Exists only for payments where `Provider = Regional` — there is no automatic Stripe-style transfer to reconcile against, so the platform tracks what it owes each consultant explicitly.

- `ConsultantId` / `PaymentId` → which consultant is owed money, and for which specific payment.
- `AmountOwed` / `Currency` → the consultant's 80% share, in the original charge currency (README §3.3.1 — never converted to USD for this calculation).
- `Status` → `Pending`, `Paid`, or `Refunded`. `Refunded` is set if the underlying `Payment` is refunded before this entry was settled — the row is kept (not deleted) as an audit record. A refund arriving *after* an entry is already `Paid` is a clawback scenario (the consultant already received money for a now-refunded appointment) and requires manual admin reconciliation — the system does not attempt to resolve this automatically.
- `SettledAt` / `SettledByAdminUserId` → set when an admin confirms the bank transfer was actually made, via the minimal Admin Dashboard (README §3.3.2). This is a manual confirmation, not an automated payment event — there is no webhook for a bank transfer the platform itself initiates outside the system.

**Not created at all for `Provider = Stripe` payments** — those are paid out automatically via Stripe Connect and never touch this table.

### `Users.Role = "Admin"` — added v1.7

`Role` was already a generic `string` column, so no schema change is needed to store `"Admin"` alongside `"Patient"`/`"Consultant"` — this is a value-domain change, not a structural one. What *is* structural: an Admin `User` has **no row in either `CONSULTANT_PROFILES` or `PATIENT_PROFILES`** — the two `0..1` relationships from `USERS` simply stay empty for that user. This is consistent with, not an exception to, the existing mutual-exclusivity design (README §3.1) — Admin was never part of the Patient/Consultant either-or in the first place. Admin `User` rows are provisioned directly in the database, never through `POST /auth/register` (README §3.1).

### `StripeConnectAccountId` / `StripeOnboardingComplete` — added v1.7, 🔁 moved from `ConsultantProfiles` to `ConsultantPaymentAccounts` (Payments service) in v1.8

Both fields are **null/false by default and remain so for Regional-path consultants** (`Country` outside Stripe's supported list) — they never onboard to Stripe Connect at all, since their payments never route through `IPaymentProvider.Stripe`. For Stripe-path consultants: `StripeConnectAccountId` is set once `POST /consultants/me/stripe-onboarding` creates the Express account; `StripeOnboardingComplete` flips to `true` once Stripe reports KYC requirements are satisfied (README §3.3.1a). A `Payment` cannot be created for a Stripe-path consultant while `StripeOnboardingComplete = false`.

### `Payments.ProviderFee` / `NetAmount` — added v1.7

Replaces an earlier estimated-fee approach (`~2.9% + 30¢`) with the actual fee the provider reports for that specific transaction (README §3.3.1b) — fetched from Stripe's Balance Transaction API on the Stripe path, or the regional gateway's equivalent reporting on the Regional path. `NetAmount = Amount − ProviderFee`, populated once the provider confirms the fee (typically alongside the webhook that confirms payment success), not estimated at `Payment` creation time.


---

## Microservices Data Ownership (added v1.8)

This section lists what changed in the data model as a result of the move to microservices (README §1.1). Anything not listed here is unchanged.

### Rules
- **One database per service; one writer per table.** No service queries another service's database. Cross-service data is obtained through events (replicas) or `/internal/*` calls.
- **No cross-service foreign keys.** Columns marked `"ref <Service>.<Entity>"` in the diagrams above are plain GUIDs. Referential integrity is the responsibility of the owning service plus events (for example, a deleted user is announced by an event, never cascaded by a constraint).
- **Participants are identified by `UserId` everywhere outside Profiles.** `Appointments.PatientId` / `ConsultantId`, `PayoutLedgerEntries.ConsultantId`, `ChatMessages.SenderId`, `Notifications.UserId` and `UserDeviceTokens.UserId` all hold `Identity.Users.Id`. Earlier versions pointed `Appointments` at the profile tables; that would force Scheduling to ask Profiles who a participant is.
- **Every service has `OUTBOX_MESSAGES` and `INBOX_MESSAGES`.** An event is inserted into the outbox in the same local transaction as the state change; a relay publishes it and sets `PublishedAt`. A consumer inserts the message ID into the inbox first and skips the message if the insert fails on the primary key (the same "insert is the atomicity boundary" idea as `STRIPE_WEBHOOK_EVENTS`).

### New tables
- **`CONSULTANT_SNAPSHOT` (Scheduling)** — replica of the few consultant attributes booking needs: `TimeZoneId`, `Country`, `IsVerified` (from `ConsultantProfileChanged`) and `PaymentAccountReady` (from `ConsultantPaymentAccountChanged`). Used only to gate booking and to convert availability to UTC; Profiles and Payments remain the sources of truth.
- **`APPOINTMENT_ACCESS` (Communication)** — replica of who may chat/call for an appointment and in which state (from Scheduling's `AppointmentConfirmed`, `ConsultationStarted`, `AppointmentCancelled`, `AppointmentNoShow`, `ConsultationCompleted`). Lets the chat hub authorize every message locally, with no cross-service call per message.
- **`CONSULTANT_PAYMENT_ACCOUNTS` (Payments)** — takes over `StripeConnectAccountId` and `StripeOnboardingComplete`, which were on `CONSULTANT_PROFILES`. They are payment-domain data and are now removed from the Profiles database. A consultant on the Regional path simply has no row (or a row with `StripeConnectAccountId` null) and `PaymentAccountReady` is true by definition.

### Changed tables
- `CONSULTANT_PROFILES` — loses the two Stripe fields (moved as above).
- `PAYMENTS.AppointmentId` — now `UK` plus a plain reference; the one-payment-per-appointment rule is enforced by this unique index inside Payments instead of by a foreign key.
- `AI_JOBS` — gains `AppointmentId`, because the summary job must fetch chat messages from Communication, which keys messages by appointment. `ConsultationId` is `UK` (also the Inbox-level duplicate guard for `ConsultationCompleted`).
- `FAILED_LOGIN_ATTEMPTS` — the loose relationship line to `USERS` is dropped. The table never had a `UserId` (the attempted email may not belong to anyone), so the line was misleading.

### Guarantees that survive unchanged (because the data stays together)
- **Booking concurrency and patient overlap:** both filtered unique indexes live on `APPOINTMENTS` in the Scheduling database.
- **Ledger/refund consistency:** `PAYMENTS` and `PAYOUT_LEDGER_ENTRIES` are in the same Payments database, so reversing a ledger entry on refund is still one local transaction.
- **Webhook deduplication:** `STRIPE_WEBHOOK_EVENTS` is in Payments, next to the payment it affects.
- **Summary uniqueness:** `AI_SUMMARIES.ConsultationId UK` is in the AI database, next to `AI_JOBS`.

### Guarantees that became eventual
- A user's profile exists shortly after registration (not in the same transaction).
- `Appointment = Confirmed` follows `Payment = Paid` after a short delay.
- `ConsultantSnapshot`, `AppointmentAccess` and notification delivery lag their source services by the event-delivery time.
