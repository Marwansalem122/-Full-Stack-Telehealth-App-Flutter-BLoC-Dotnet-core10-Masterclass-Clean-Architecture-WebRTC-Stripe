# AI Telehealth Platform — Sequence Diagrams

**System Design Series · Document 3 of 5** (ERD → Architecture → **Sequence Diagrams** → API Contract → Security Deep-Dive)
**Stack:** ASP.NET Core 10 services (Clean Architecture, CQRS/MediatR in-process) behind a YARP gateway + RabbitMQ + SQL Server (one database per service) + Flutter (Clean Architecture, BLoC)
**Status:** v13 — 🔁 rewritten for the microservices architecture (README §1.1). Diagrams 1, 2, 3, 8 and 9 are now cross-service sagas (Outbox → broker → Inbox, idempotent consumers, compensations). Diagram 11 (registration) is new. Diagrams 4–7 and 10 are annotated with the service that owns them. Rules carried over unchanged inside their service: filtered unique indexes (Scheduling), webhook dedup by `INSERT` first (Payments), atomic job claim and bounded retry (AI), and `StartedAt` meaning "both participants have joined".

---

## How to read these diagrams

- **Participants are services** (Identity, Profiles, Scheduling, Payments, Communication, AI). The Gateway is drawn only in Diagram 1; every external request enters through it.
- `->>` is a **synchronous** call. `--)` is an **asynchronous event** delivered through the broker: written to the sender's outbox in the same transaction as its state change, delivered at-least-once, deduplicated by the receiver's inbox.
- **Every database write shown inside one service is one local transaction. No transaction spans two services.** Where the earlier design relied on one big transaction, the diagram now shows an event and, where needed, a compensation.

**Diagrams:** 1 Booking → Payment → Confirmation · 2 WebRTC call establishment (with consultant overrun) · 3 Consultation → AI summary · 4 Forgot / reset password · 5 Email verification · 6 Refresh-token rotation and reuse detection · 7 Flutter → native SDK · 8 Cancellation + refund · 9 No-show detection · 10 Push notification delivery · 11 Registration (Identity → Profiles)

---

## 1. Booking → Payment → Confirmation

```mermaid
sequenceDiagram
    participant P as Patient (Flutter)
    participant GW as Gateway
    participant SC as Scheduling
    participant PY as Payments
    participant PSP as Stripe / regional gateway
    participant CM as Communication

    P->>GW: POST /appointments (Idempotency-Key)
    GW->>SC: forward (JWT already validated)
    SC->>SC: check emailConfirmed claim + ConsultantSnapshot (verified, country set, payment account ready)
    alt Appointment with this key already exists
        Note over SC: Resume. Skip creation and go straight to the payment step below
    else New key
        SC->>SC: check availability, then INSERT Appointment (PendingPayment)
        Note right of SC: Filtered unique indexes on (ConsultantId, ScheduledStartUtc) and (PatientId, ScheduledStartUtc) WHERE Status NOT IN (Cancelled, NoShow, PaymentFailed)
    end
    SC->>PY: POST /internal/payments (appointmentId, consultantId, same Idempotency-Key)
    PY->>PY: resolve provider from consultant country, INSERT Payment (Pending) if absent
    PY->>PSP: create PaymentIntent (Idempotency-Key)
    alt Provider call fails
        PSP-->>PY: error
        PY-->>SC: 502
        SC-->>P: 502 Payment initialization failed (appointment stays PendingPayment, retry with the SAME key resumes here)
    else PaymentIntent created
        PSP-->>PY: PaymentIntent + ClientSecret
        PY->>PY: store PaymentIntentId (ClientSecret is not persisted)
        PY-->>SC: paymentId + clientSecret
        SC-->>P: 201 appointmentId + clientSecret
    end
    P->>PSP: confirm payment (SDK, client side)
    Note over P,PSP: Backend never trusts this step
    PSP->>PY: webhook payment_intent.succeeded (via Gateway)
    PY->>PY: verify signature
    PY->>PY: BEGIN TX, INSERT StripeWebhookEvent
    alt Insert fails (unique violation)
        PY->>PY: ROLLBACK
        PY-->>PSP: 200 OK (already processed)
    else Claimed
        PY->>PY: Payment = Paid, Regional path also INSERT PayoutLedgerEntry, INSERT outbox PaymentSucceeded
        PY->>PY: COMMIT
        PY-->>PSP: 200 OK
        PY--)SC: PaymentSucceeded
        SC->>SC: inbox dedup
        alt Appointment is PendingPayment
            SC->>SC: Appointment = Confirmed, INSERT Consultation (Scheduled), INSERT outbox AppointmentConfirmed
            SC--)CM: AppointmentConfirmed
            CM->>CM: inbox dedup, update AppointmentAccess, INSERT Notification
            CM-->>P: SignalR + FCM appointment confirmed
        else Appointment already expired or cancelled
            SC--)PY: RefundRequested (orphaned payment)
            Note over SC,PY: Compensation. Payments refunds the patient
        end
    end
```

### What this flow locks in before implementation

- **Two idempotency layers, same key.** `POST /appointments` carries a client-generated `Idempotency-Key` stored as `Appointment.IdempotencyKey` (unique, Scheduling database). The *same* value is sent to Payments, which uses it as `Payment.IdempotencyKey` and as the provider's idempotency key. Payments' "create or get" is idempotent, so the old three-way retry branching collapses to: *get-or-create the appointment by key, then always call create-or-get payment*. A retry after a lost response, or after Payments was down, simply resumes.
- **The double-booking guarantee is unchanged** because `Appointments` lives entirely in the Scheduling database, so the two filtered unique indexes still commit atomically with the insert. This is the main reason `Appointments` must never be split across services.
- **Booking preconditions come from a local replica**, `ConsultantSnapshot` (verified, country set, payment account ready), not from calls to Profiles or Payments. The replica can be briefly stale: a consultant verified a moment ago may be rejected, or one just de-verified may still be accepted. That window is accepted for gating; the owning services remain the source of truth.
- **The webhook is atomic inside Payments only.** `StripeWebhookEvent` (insert-first dedup) + `Payment = Paid` + ledger entry + outbox row commit together. `Appointment = Confirmed` is **no longer** in that transaction: it happens when Scheduling consumes `PaymentSucceeded`. There is now a short window where the payment is `Paid` and the appointment is still `PendingPayment`. A reconciliation job in Scheduling closes the case where that window gets stuck, and the `PendingPayment` expiry job asks Payments for the payment status before it expires anything.
- **Orphaned payments are compensated, not ignored.** If `PaymentSucceeded` arrives for an appointment that is no longer `PendingPayment` (expired, slot possibly rebooked), Scheduling asks Payments to refund.
- **Verify the signature first, then touch `StripeEventId`.** The event ID is untrusted until the signature proves the payload came from the provider.
- **`ClientSecret` is never persisted.** For an existing `PaymentIntent`, Payments re-retrieves it from the provider on each create-or-get.
- **Persist first, deliver second.** The `Notification` row is committed in Communication before SignalR or FCM delivery is attempted.

---

## 2. WebRTC Call Establishment

```mermaid
sequenceDiagram
    participant P as Patient
    participant Hub as Communication hub
    participant SC as Scheduling
    participant C as Consultant

    P->>Hub: JoinCall(appointmentId)
    Hub->>SC: POST /internal/appointments/{id}/join (userId from JWT)
    SC->>SC: check participant, status in Confirmed or InProgress, record arrival (earliest wins), check consultant not InProgress elsewhere
    alt Not a participant, or wrong status
        SC-->>Hub: rejected
        Hub-->>P: Cannot join call
    else Consultant still in a prior consultation (overrun)
        SC-->>Hub: waiting
        Hub->>Hub: remember waiting patient (in memory), INSERT Notification (consultant running behind)
        Hub-->>P: waiting state, not an error
        Note over P,C: The prior call is never force-disconnected
        SC--)Hub: ConsultationCompleted (prior consultation, carries consultantUserId)
        Hub-->>P: consultant ready (client re-invokes JoinCall)
    else Ready
        SC-->>Hub: ready (other participant id)
        Hub->>C: IncomingCall (SignalR, FCM if offline)
        C->>Hub: JoinCall(appointmentId)
        Hub->>SC: POST /internal/appointments/{id}/join
        SC->>SC: ConsultantJoinedAt = now, both present so StartedAt = now, Appointment = InProgress, INSERT outbox ConsultationStarted
        SC-->>Hub: started

        P->>Hub: SDP Offer
        Hub->>C: relay SDP Offer
        C->>Hub: SDP Answer
        Hub->>P: relay SDP Answer
        P->>Hub: ICE Candidates
        Hub->>C: relay ICE Candidates

        Note over P,C: Signaling only. No service carries media

        alt Direct P2P succeeds (STUN)
            P->>C: media (audio/video), direct
        else P2P fails (restrictive NAT or firewall)
            P->>C: media relayed via TURN
        end
    end
```

### What this flow locks in before implementation

- **Authorization is two checks, not one, and it is owned by Scheduling.** Identity (is this caller a participant?) and state (is this appointment currently joinable?) are decided by the service that owns the appointment, through a synchronous internal call, because `JoinCall` also *writes* (arrival timestamps, call start). The Communication hub never decides this from its replica.
- **Arrival and call start are separate events.** `PatientJoinedAt` / `ConsultantJoinedAt` record each side showing up; `Consultation.StartedAt` and `Appointment = InProgress` are set only when the second participant arrives. A waiting patient has still *arrived*, so a consultant who never shows is classified `ConsultantNoShow` (full refund), not `MutualNoShow`.
- **Overrun follows README §4 (soft delay).** The patient gets a "running behind" notification and waits. The "consultant ready" signal comes from the `ConsultationCompleted` event, which must carry `consultantUserId` so the hub can find the waiting patient. The waiting list is in memory: if Communication restarts, the patient's client re-invokes `JoinCall` on reconnect, which is idempotent.
- **Open question (undecided):** a consultant legitimately overrunning can still reach the no-show deadline for the next patient. Whether the no-show job should skip appointments where the consultant is `InProgress` elsewhere, and trigger the reschedule path from README §4 instead, still needs a decision.
- **The hub's job ends at signaling.** Once the peer connection is established the hub is out of the path. STUN is tried first and TURN is the runtime fallback.
- **Dependency:** if Scheduling is down, `JoinCall` fails with a clear error rather than guessing from the replica.

---

## 3. Consultation → AI Summary

```mermaid
sequenceDiagram
    participant C as Consultant
    participant SC as Scheduling
    participant AI as AI service
    participant BG as AI worker
    participant CM as Communication
    participant LLM as IAIService → LLM

    C->>SC: POST /consultations/{appointmentId}/complete (via Gateway)
    SC->>SC: authorize (consultant of this appointment, status InProgress)
    SC->>SC: BEGIN TX, Consultation = Completed, Appointment = Completed, INSERT outbox ConsultationCompleted
    SC->>SC: COMMIT
    SC-->>C: 200 OK (immediate, aiSummary is Pending)
    SC--)AI: ConsultationCompleted
    SC--)CM: ConsultationCompleted
    AI->>AI: inbox dedup, INSERT AIJob (Pending, ConsultationId UNIQUE)

    loop Poll for work
        BG->>AI: atomic claim, Pending to Processing (1 row)
        BG->>CM: GET /internal/appointments/{id}/messages (chat context)
        BG->>LLM: SummarizeConsultationAsync(context)
        alt Success
            LLM-->>BG: structured output (JSON)
            BG->>BG: validate structured output
            BG->>AI: BEGIN TX, INSERT AISummary, AIJob = Completed, INSERT outbox ConsultationSummaryReady, COMMIT
            AI--)CM: ConsultationSummaryReady
            CM->>CM: INSERT Notification
            CM-->>C: SignalR + FCM summary ready
        else Failure (timeout, rate limit, invalid output, or chat fetch failed)
            alt RetryCount below MaxRetries
                BG->>AI: RetryCount++, Status = Pending (backoff delay)
            else MaxRetries reached
                BG->>AI: Status = Failed, INSERT outbox ConsultationSummaryFailed
            end
        end
    end
```

### What this flow locks in before implementation

- **The job is created by the AI service, not inside the completion transaction.** `Consultations` and `AIJobs` are in different databases, so one transaction cannot cover both. The guarantee now comes from the Outbox (the `ConsultationCompleted` event commits atomically with the completion, so it cannot be lost) and the Inbox (a redelivered event cannot create a second job). `AISummaries.ConsultationId UNIQUE` remains the final backstop.
- **Between completion and job creation there is a brief gap** where `GET /consultations/{appointmentId}` finds no job. The Gateway composes this endpoint from Scheduling and AI and reports `aiSummary.status = Pending` in that case.
- **The API's timeline still ends immediately.** The consultant is never kept waiting on the LLM.
- **Job claiming is atomic** (a single conditional update), so several AI worker instances could never claim the same job.
- **Context is v1-scoped to chat messages**, fetched from Communication through an internal API when the job runs. If that call fails, the attempt counts as a failure and is retried. Voice transcription is v2.
- **Persisting the summary, completing the job, and writing the outbox row are one AI-local transaction**, so a crash cannot leave the job stuck `Processing` with the summary already saved.
- **Retry is bounded** and ends in a terminal `Failed` state that is reported through an event, not silently dropped.

---

## Cross-cutting pattern: persist first, publish second

Every flow ends the same way: **commit the state change and its outbox row in one local transaction, then let the broker deliver**. Delivery to the user (SignalR, FCM) happens only after the receiving service has committed its own notification record.

```
Booking:      [Payment = Paid + outbox]  (Payments TX)
           → [Appointment = Confirmed + outbox]  (Scheduling TX)
           → [Notification]  (Communication TX) → SignalR / FCM
AI summary:   [Consultation = Completed + outbox]  (Scheduling TX)
           → [AIJob created]  (AI TX) → … → [AISummary + AIJob = Completed + outbox]  (AI TX)
           → [Notification]  (Communication TX) → SignalR / FCM
```

SignalR and FCM are **delivery mechanisms, not sources of truth**: if the recipient is offline, the notification stays unread in the `Notifications` table. Because every hop is at-least-once, every consumer deduplicates by message ID.

**Next in the System Design series:** the API Contract and Security Deep-Dive, rewritten for the Gateway and per-service endpoints.

---

## 4. Forgot / Reset Password

> 🔁 Entirely inside the **Identity** service, including the email provider call. Raw tokens never leave Identity: they are not published as events and never sit in an outbox row.

### 4.1 Forgot Password — Anti-Enumeration Flow

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as Identity service
    participant DB as identity database
    participant MQ as Email Service (SendGrid/AWS SES)

    F->>API: POST /auth/forgot-password { email }
    API->>DB: SELECT User WHERE Email = ?
    alt User exists AND EmailConfirmed = true
        API->>DB: DELETE old unused tokens for this user
        API->>API: Generate crypto-random token (256-bit)
        API->>API: Hash token (SHA256)
        API->>DB: INSERT PasswordResetToken (TokenHash, ExpiresAt = Now+1h)
        API->>MQ: Send reset email (raw token in URL)
        Note right of API: URL: /reset-password?token=RAW_TOKEN&email=user@example.com
    else User does NOT exist OR EmailConfirmed = false
        Note right of API: Do NOTHING — no DB write, no email
    end
    API-->>F: 200 OK { "message": "If this email exists..." }
    Note right of F: نفس الرد تمامًا في الحالتين — لا يوجد طريقة للتمييز
```

**Key decisions locked:**
- **Same response regardless of existence** — prevents user enumeration.
- **Timing normalization** — the "not found" path may include a small random delay (50–150ms) so both paths take approximately the same time, preventing timing attacks.
- **No email to unverified addresses** — prevents email bombing of arbitrary addresses.
- **Token hashing** — only `SHA256(Token)` is persisted; raw token exists only in the user's email inbox.

### 4.2 Reset Password — Session Kill

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as Identity service
    participant DB as identity database

    F->>API: POST /auth/reset-password { token, email, newPassword }
    API->>API: Hash incoming token (SHA256)
    API->>DB: SELECT token WHERE TokenHash = ? AND User.Email = ?
    alt Token not found OR expired OR already used
        API-->>F: 400 Bad Request { "title": "Invalid or expired token" }
    else Token valid
        API->>API: Validate newPassword against policy
        API->>DB: BEGIN TRANSACTION
        API->>DB: UPDATE User.PasswordHash (ASP.NET Core Identity)
        API->>DB: UPDATE PasswordResetToken SET IsUsed = true, UsedAt = Now
        API->>DB: DELETE ALL RefreshTokens for this user
        API->>DB: COMMIT
        API-->>F: 200 OK { "message": "Password reset successful. Please log in." }
    end
```

**Key decisions locked:**
- **Single-use token** — `IsUsed` flag makes the token permanently invalid after first use.
- **Post-reset nuclear option** — all `RefreshTokens` for the user are deleted, forcing re-login on all devices. This is a security-first decision: if the user forgot their password, we assume they may have been compromised.
- **Transaction boundary** — password update + token consumption + session invalidation happen in one transaction. A crash can't leave the password updated but sessions still valid.

---

## 5. Email Verification

> 🔁 **Identity** service. Registration itself now also emits `UserRegistered` (see Diagram 11); the verification flow shown here is unchanged.

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as Identity service
    participant DB as identity database
    participant MQ as Email Service

    F->>API: POST /auth/register { email, password, role }
    API->>API: Validate password policy
    API->>API: Generate verification token (256-bit)
    API->>API: Hash token (SHA256)
    API->>DB: TRANSACTION:
    Note right of DB: 1. INSERT User (EmailConfirmed = false)
    Note right of DB: 2. INSERT Profile (Patient/Consultant)
    Note right of DB: 3. Store EmailVerificationTokenHash
    API->>DB: COMMIT
    API->>MQ: Send verification email (raw token in link)
    API-->>F: 201 Created { userId, emailConfirmed: false }
    Note right of F: Flutter shows "Please verify your email" screen

    F->>API: POST /auth/verify-email { email, token }
    API->>API: Hash incoming token
    API->>DB: SELECT User WHERE Email = ? AND TokenHash = ?
    alt Token valid and not expired (24h)
        API->>DB: UPDATE User SET EmailConfirmed = true, TokenHash = NULL
        API-->>F: 200 OK { emailConfirmed: true }
    else Token invalid/expired
        API-->>F: 400 Bad Request
    end
```

**Key decisions locked:**
- **Verification gate** — `EmailConfirmed = false` blocks booking (`POST /appointments` returns `403`) and payment (implicitly, via booking block).
- **Token storage** — `EmailVerificationTokenHash` on `Users` table (v1 minimal). v2 may split to a separate `EmailVerificationTokens` table for audit trail.
- **Auto-send on registration** — no separate "send verification" step required; the email goes out automatically as part of the registration transaction.

---

## 6. Refresh Token Rotation & Reuse Detection

> 🔁 **Identity** service. Tokens are RS256-signed and validated offline by the Gateway and every service (README §1.1); rotation and reuse detection are unchanged. A family-wide revocation is still one bulk update inside Identity's own database.

### 6.1 Normal Rotation

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as Identity service
    participant DB as identity database

    F->>API: POST /auth/refresh { refreshToken }
    API->>API: Hash incoming token (SHA256)
    API->>DB: SELECT token WHERE TokenHash = ? AND RevokedAt IS NULL AND ExpiresAt > Now
    alt Token not found OR expired OR revoked
        API-->>F: 401 Unauthorized (generic)
    else Token valid
        API->>API: Generate new crypto-random token
        API->>API: Hash new token (SHA256)
        API->>DB: BEGIN TRANSACTION
        API->>DB: INSERT new RefreshToken (same FamilyId)
        API->>DB: UPDATE old token: RevokedAt = Now, ReplacedByTokenId = newId, Reason = ReplacedByRotation
        API->>DB: COMMIT
        API->>API: Issue new JWT access token
        API-->>F: 200 OK { accessToken, refreshToken: NEW_RAW, expiresIn: 3600 }
    end
```

### 6.2 Reuse Detection — Theft Scenario

```mermaid
sequenceDiagram
    participant Attacker as Attacker (stole old token)
    participant Legit as Legitimate User
    participant API as Identity service
    participant DB as identity database

    Note over Attacker,Legit: Attacker tries to use a token that was already rotated
    Attacker->>API: POST /auth/refresh { stolenOldToken }
    API->>API: Hash token
    API->>DB: SELECT token
    API->>DB: Token found BUT RevokedAt IS NOT NULL (already rotated!)
    API->>DB: BEGIN TRANSACTION
    API->>DB: UPDATE token SET RevocationReason = ReuseDetected
    API->>DB: DELETE ALL RefreshTokens WHERE FamilyId = thisFamily
    API->>DB: COMMIT
    API-->>Attacker: 401 Unauthorized (generic)

    Note over Legit: Legitimate user tries to use their latest valid token
    Legit->>API: POST /auth/refresh { hisValidToken }
    API->>DB: Token found BUT family was wiped (ReuseDetected)
    API-->>Legit: 401 Unauthorized (generic)
    Note right of Legit: User forced to re-login — attacker is also blocked
```

**Key decisions locked:**
- **Family binding** — all tokens from the same initial login share a `FamilyId`. This enables the "nuclear option": one detected reuse invalidates the entire family.
- **Generic 401** — regardless of failure reason (expired, revoked, reuse detected), the response is identical. No information leakage to attackers.
- **Token lifetime** — Refresh: 7 days. Access (JWT): 15 minutes.
- **Cleanup** — Hosted BackgroundService deletes expired tokens (>30 days old) to prevent table bloat.

---

## Cross-cutting pattern: persist first, publish second (extended)

The auth flows (4 to 6) are single-service and keep their original guarantees: password change or reset, token revocation, and the audit row happen in **one Identity transaction**, which is still possible because all of those tables live in the Identity database. Email is sent **after** the transaction commits, so a crash between commit and send means the user clicks "resend" rather than ending up with an inconsistent token.

---

## 7. Flutter → Native SDK Communication (Platform Channels)

> 🔁 Client-side only. Unchanged by the microservices decision: the Flutter app talks to a single Gateway, and the native layer is not aware of the backend topology.

This diagram shows how the Flutter app delegates platform-specific capabilities to native Kotlin (Android) and Swift (iOS) code while maintaining Clean Architecture boundaries.

### 7.1 WebRTC Media Initialization

```mermaid
sequenceDiagram
    participant F as Flutter (Dart)
    participant B as BLoC / UseCase
    participant D as Domain Interface (Dart)
    participant R as NativeRepository (Dart)
    participant CH as MethodChannel
    participant NA as Native Plugin (Kotlin/Swift)
    participant OS as OS APIs (Camera2/AVFoundation)

    F->>B: User taps "Join Call"
    B->>D: IWebRTCNativeService.initializeLocalStream()
    D->>R: WebRTCNativeServiceImpl
    R->>CH: invokeMethod('initializeLocalStream', args)
    CH->>NA: onMethodCall received
    NA->>OS: Camera2 / AVFoundation setup
    OS-->>NA: Local media stream ready
    NA-->>CH: result.success(streamId)
    CH-->>R: Future completes
    R-->>D: Stream initialized
    D-->>B: Success
    B-->>F: Update UI (show local preview)
```

### 7.2 Secure Storage — Hardware-Backed Key Generation

```mermaid
sequenceDiagram
    participant F as Flutter (Dart)
    participant B as BLoC / UseCase
    participant D as Domain Interface (Dart)
    participant R as NativeRepository (Dart)
    participant CH as MethodChannel
    participant NA as Native Plugin (Kotlin/Swift)
    participant OS as Keystore / Secure Enclave

    F->>B: Chat message to send
    B->>D: ISecureStorageNativeService.getOrCreateEncryptionKey()
    D->>R: SecureStorageNativeServiceImpl
    R->>CH: invokeMethod('getOrCreateKey', {keyAlias: 'chat_encryption'})
    CH->>NA: onMethodCall received
    alt Key exists in Keystore/Secure Enclave
        NA->>OS: Retrieve existing key
        OS-->>NA: Key reference (never leaves hardware)
    else Key does not exist
        NA->>OS: Generate new AES-256-GCM key (hardware-backed)
        OS-->>NA: Key created
    end
    NA->>NA: Encrypt plaintext using hardware key
    NA-->>CH: result.success(encryptedData)
    CH-->>R: Encrypted payload
    R-->>D: Encrypted data ready
    D-->>B: Return encrypted content
    B->>B: Send encrypted content via SignalR
```

### 7.3 Incoming Call — CallKit (iOS) / ConnectionService (Android)

```mermaid
sequenceDiagram
    participant API as Backend (via Gateway)
    participant PN as Push Notification (FCM/APNs)
    participant NA as Native Plugin (Kotlin/Swift)
    participant OS as CallKit / ConnectionService
    participant CH as EventChannel
    participant F as Flutter (Dart)
    participant B as BLoC

    API->>PN: Send push notification (v2)
    PN->>NA: Notification received (background)
    NA->>OS: Report incoming call
    OS->>OS: Show system call UI
    OS-->>NA: User answered
    NA->>CH: EventChannel.send({event: 'call_answered'})
    CH->>F: Stream listener triggered
    F->>B: IncomingCallAnswered event
    B->>B: Navigate to call screen
    B->>B: JoinCall via SignalR
```

> **⚠️ Note:** Push notifications (FCM/APNs) are v2, but the native plugin structure for CallKit/ConnectionService must be designed in v1 so the architecture supports it. In v1, the incoming call is triggered by SignalR while the app is foreground, but the native service registration happens at app startup.

### What these diagrams lock in

- **Native code is a capability provider, not a decision maker.** All business logic (when to start a call, what to encrypt) stays in Dart Domain Layer.
- **MethodChannel for request/response** (synchronous-like calls: initialize camera, encrypt data).
- **EventChannel for streaming events** (asynchronous: incoming call events, ICE candidate events from native WebRTC).
- **Hardware-backed encryption keys never leave the secure hardware.** The native plugin encrypts/decrypts on the native side; only ciphertext crosses the Platform Channel boundary.
- **Clean Architecture preserved:** Domain Layer defines interfaces; Data Layer implements them using Platform Channels.


---

## 8. Cancellation + Refund Flow

Patient-initiated and consultant-initiated cancellations follow the same rule: full automatic refund if cancelled more than 24 hours before the scheduled time, no refund within 24 hours.

```mermaid
sequenceDiagram
    participant U as User (Patient or Consultant)
    participant SC as Scheduling
    participant PY as Payments
    participant PSP as Stripe / regional gateway
    participant CM as Communication

    U->>SC: POST /appointments/{id}/cancel { reason } (via Gateway)
    SC->>SC: authorize (participant), status must be Confirmed
    alt Not cancellable
        SC-->>U: 409 Conflict
    else Cancellable
        SC->>SC: BEGIN TX, Appointment = Cancelled (reason, cancelledBy, cancelledAt), INSERT outbox AppointmentCancelled (refundEligible)
        SC->>SC: COMMIT
        SC-->>U: 200 OK { status: Cancelled, refund: { eligible, status: Pending or None } }
        SC--)CM: AppointmentCancelled
        CM->>CM: update AppointmentAccess, INSERT Notification for the other participant
        CM-->>U: SignalR + FCM (other participant)
        SC--)PY: AppointmentCancelled
        alt refundEligible
            PY->>PY: inbox dedup, load Payment (must be Paid)
            PY->>PSP: create refund (idempotent on paymentId)
            alt Refund creation fails
                PSP-->>PY: error
                PY->>PY: RefundStatus = Failed, INSERT outbox RefundFailed
                PY--)CM: RefundFailed (notify patient and support)
            else Refund created
                PSP-->>PY: refund object
                PY->>PY: BEGIN TX, StripeRefundId, RefundStatus = Pending
                opt Provider is Regional
                    PY->>PY: PayoutLedgerEntry Pending to Refunded, or flag for manual reconciliation if already Paid
                end
                PY->>PY: COMMIT
            end
        else Within the 24 hour window
            Note over PY: No refund, ledger entry unchanged
        end
    end

    Note over PSP,PY: Later, provider webhook charge.refunded (or its regional equivalent)
    PSP->>PY: webhook
    PY->>PY: verify signature, BEGIN TX, INSERT StripeWebhookEvent (dedup)
    PY->>PY: RefundStatus = Succeeded, RefundedAt = now, INSERT outbox RefundSucceeded, COMMIT
    PY--)CM: RefundSucceeded
    CM->>CM: INSERT Notification (refund processed)
    CM-->>U: SignalR + FCM to the patient
```

### What this flow locks in

- **Cancellation is decided by Scheduling, the money by Payments.** The cancel request returns as soon as the appointment is cancelled and the event is in the outbox. Refund initiation is **asynchronous**, so the response says `refund: { eligible, status: Pending }` rather than the final provider result; a failed refund arrives later as a notification and is handled by support.
- **The ledger and refund state still can never disagree**, now for a different reason: `Payments` and `PayoutLedgerEntries` live in the same service, so setting `RefundStatus = Pending` and moving the ledger entry to `Refunded` is one Payments transaction.
- **The already-settled case is not auto-resolved.** If the ledger entry was already `Paid` before the refund arrived, the consultant has been paid for a refunded appointment. That is a clawback and is flagged for manual reconciliation.
- **Same 24 hour rule for both parties**, evaluated once in Scheduling and carried in the event, so Payments never recomputes it.
- **Redelivered `AppointmentCancelled` is harmless:** the inbox deduplicates and the refund call is idempotent.
- **Earnings:** `GET /consultants/me/earnings` excludes `RefundStatus = Succeeded`, on either payment path.

---

## 9. No-Show Detection

Detection runs inside **Scheduling** because it needs only Scheduling's own data (`PatientJoinedAt`, `ConsultantJoinedAt`, `StartedAt`). The refund consequence is handled by Payments through an event.

### 9.1 Normal Call Start (for contrast)

```mermaid
sequenceDiagram
    participant P as Patient
    participant Hub as Communication hub
    participant SC as Scheduling
    participant C as Consultant

    P->>Hub: JoinCall(appointmentId)
    Hub->>SC: internal join
    SC->>SC: validate participant, status Confirmed, PatientJoinedAt = now, COMMIT
    SC-->>Hub: waiting for the other side
    Hub->>C: IncomingCall
    Note over P,C: Only one side has arrived. StartedAt is still NULL and the appointment is still Confirmed

    C->>Hub: JoinCall(appointmentId)
    Hub->>SC: internal join
    SC->>SC: ConsultantJoinedAt = now, both present so StartedAt = now, Appointment = InProgress, outbox ConsultationStarted, COMMIT
    Note over P,C: The no-show job ignores this appointment because StartedAt is set once BOTH have joined
```

### 9.2 No-Show Detection — Background Job

```mermaid
sequenceDiagram
    participant J as NoShowDetectionService (Scheduling)
    participant DB as scheduling database
    participant PY as Payments
    participant CM as Communication

    loop every 5 minutes
        J->>DB: SELECT Appointments WHERE Status = Confirmed AND ScheduledStartUtc + 15 min <= now AND Consultation.StartedAt IS NULL
        loop each appointment
            J->>J: decide fault from PatientJoinedAt and ConsultantJoinedAt
            J->>DB: BEGIN TX
            J->>DB: Appointment = NoShow, Consultation.Status = PatientNoShow, ConsultantNoShow or MutualNoShow
            J->>DB: INSERT outbox AppointmentNoShow (fault)
            J->>DB: COMMIT
        end
    end

    J--)PY: AppointmentNoShow
    alt fault = ConsultantNoShow
        PY->>PY: inbox dedup, refund (idempotent), RefundStatus = Pending, Regional path ledger entry to Refunded
    else Patient or Mutual no-show
        PY->>PY: no refund (patient forfeits), payout ledger unchanged per the README policy
    end
    J--)CM: AppointmentNoShow
    CM->>CM: INSERT Notification for both parties
```

| `PatientJoinedAt` | `ConsultantJoinedAt` | Fault | Refund |
|---|---|---|---|
| null | has value | Patient | No |
| has value | null | Consultant | Full |
| null | null | Mutual | No (patient forfeits) |

### 9.3 Late Join Attempt (after NoShow marked)

```mermaid
sequenceDiagram
    participant P as Patient
    participant Hub as Communication hub
    participant SC as Scheduling

    P->>Hub: JoinCall(appointmentId)
    Hub->>SC: internal join
    SC-->>Hub: 409 appointment is NoShow (final)
    Hub-->>P: This appointment was marked as no-show
```

### What this flow locks in

- **`StartedAt` means both participants joined.** If the first arrival set it, the job's `StartedAt IS NULL` condition could never match the single-party cases and only the mutual case would be reachable.
- **A waiting patient counts as having arrived** (`PatientJoinedAt` is stamped at authorization, before the overrun check), so the fault is attributed correctly if the consultant never shows.
- **Detection is atomic inside Scheduling** (status change, fault, outbox row). The refund and the notifications are consequences delivered by events, so there is a short delay between the no-show being recorded and the refund being initiated. That is expected.
- **Late joins are rejected permanently:** once `NoShow` is set the state is final.
- **Open question (undecided):** a consultant legitimately overrunning a previous call can reach this deadline for the next patient. Whether the job should check "consultant `InProgress` elsewhere" before classifying `ConsultantNoShow` is still to be decided (README §4).

---

## 10. Push Notification Delivery — Dual Channel (SignalR + FCM)

> 🔁 Entirely inside the **Communication** service. The notification is created when Communication consumes the relevant domain event (for example `AppointmentConfirmed`); the participant labelled "API" in these diagrams is the Communication service. `JoinCall` itself is served together with Scheduling (Diagram 2).

This diagram shows how the backend delivers notifications through both channels independently. The user receives the notification via whichever channel reaches them first.

### 10.1 Appointment Confirmed — Dual Channel Delivery

```mermaid
sequenceDiagram
    participant API as Communication service
    participant DB as communication database
    participant SE as SignalR Hub
    participant FC as FCM Service
    participant F as Flutter (Foreground)
    participant NA as Native Layer (Background)

    Note over API: Consumes AppointmentConfirmed from Scheduling (broker, inbox dedup)
    API->>DB: BEGIN TRANSACTION
    API->>DB: INSERT Notification (AppointmentConfirmed)
    API->>DB: UPDATE AppointmentAccess (status = Confirmed)
    API->>DB: COMMIT

    par SignalR (in-app, real-time)
        API->>SE: SendAsync("AppointmentConfirmed", { appointmentId })
        SE->>F: Event received (app is open)
        F->>F: Show in-app notification badge
    and FCM (background/closed app)
        API->>FC: SendToTokens(userId, { title, body, data })
        alt App is open
            FC->>F: onMessage received
            F->>F: Show local notification (redundant but harmless)
        else App is backgrounded
            FC->>NA: Push received (native layer)
            NA->>NA: Show system notification
            NA->>NA: Play sound + vibration
        else App is killed
            FC->>NA: Push received (native layer wakes app)
            NA->>NA: Show system notification
            Note over NA: User taps notification → app launches → Flutter routes to appointment screen
        end
    end
```

### 10.2 Incoming Call — FCM Critical Path

```mermaid
sequenceDiagram
    participant C as Consultant
    participant Hub as SignalR Hub
    participant API as Communication service
    participant DB as communication database
    participant FC as FCM Service
    participant NA as Native Layer (iOS/Android)
    participant OS as CallKit / ConnectionService
    participant P as Patient

    C->>Hub: JoinCall(appointmentId)
    Hub->>API: Validate + record arrival (call starts only when the patient also joins)
    API->>DB: UPDATE Consultation.ConsultantJoinedAt = Now
    API->>DB: INSERT Notification (DoctorJoined)
    API->>DB: COMMIT

    Hub->>P: SignalR: IncomingCall (if connected)
    Note over Hub,P: If app is open → instant

    API->>FC: SendToTokens(patientUserId, {<br/>  type: "incoming_call",<br/>  appointmentId: "...",<br/>  consultantName: "Dr. Ahmed"<br/>})

    alt App is open
        FC->>P: onMessage (Flutter)
        P->>P: Show incoming call UI (in-app)
    else App is backgrounded or killed
        FC->>NA: Push received
        NA->>OS: Report incoming call
        OS->>OS: Show system call UI (full screen)
        OS-->>NA: User tapped "Answer"
        NA->>NA: Launch app (if killed)
        NA->>P: Route to call screen
        P->>Hub: JoinCall(appointmentId)
    end
```

### 10.3 Device Token Registration

```mermaid
sequenceDiagram
    participant F as Flutter
    participant FM as Firebase Messaging
    participant API as Communication service
    participant DB as communication database

    F->>FM: getToken()
    FM-->>F: fcm_token_xyz
    F->>API: POST /notifications/device-token { token: "fcm_token_xyz", platform: "android" }
    API->>DB: SELECT existing token?
    alt Token exists for this user
        API->>DB: UPDATE LastUsedAt = Now
    else New token
        API->>DB: INSERT UserDeviceToken
    end
    API-->>F: 204 No Content

    Note over FM,API: Later: token refreshed
    FM-->>F: onTokenRefresh(new_token)
    F->>API: POST /notifications/device-token { token: "new_token", platform: "android" }
    API->>DB: REPLACE old token with new one
    API-->>F: 204 No Content
```

### What this flow locks in

- **Dual-channel is not fallback — it's parallel.** Both SignalR and FCM fire simultaneously. The user gets the notification via whichever channel their current app state supports.
- **FCM is the only channel that works when the app is killed.** This is why it's non-negotiable for Telehealth.
- **Incoming call is the critical path.** Without FCM + CallKit/ConnectionService, a patient with the app killed would completely miss a call — unacceptable.
- **Token lifecycle:** Register on first launch, refresh on `onTokenRefresh`, delete on logout. Stale tokens are cleaned up periodically.
- **Payload structure:** FCM messages include `type` and `appointmentId` so the native layer can route correctly without backend calls.

---

## 11. Registration (Identity → Profiles)

```mermaid
sequenceDiagram
    participant P as User (Flutter)
    participant ID as Identity
    participant MAIL as Email provider
    participant PR as Profiles

    P->>ID: POST /auth/register { email, password, role } (via Gateway)
    ID->>ID: validate (role must be Patient or Consultant), hash password
    ID->>ID: BEGIN TX, INSERT User, verification token hash, INSERT outbox UserRegistered
    ID->>ID: COMMIT
    ID->>MAIL: send verification email (raw token, after commit)
    ID-->>P: 201 Created
    ID--)PR: UserRegistered (userId, role, name)
    PR->>PR: inbox dedup, INSERT empty profile (idempotent on userId)
    Note over P,PR: If the user calls GET /patients/me or /consultants/me before the event is processed, Profiles creates the empty profile on demand (role taken from the JWT)
```

### What this flow locks in

- **"Every user has exactly one matching profile" is now eventually true**, not transactionally true. The on-demand creation in `GET /me` means the user never observes the gap.
- **Creation is idempotent on `userId`**, so a redelivered `UserRegistered` or a race between the event and `GET /me` cannot create two profiles.
- **Email is sent after the commit.** If the process dies between commit and send, the user uses "resend verification" (the endpoint already exists); the raw token is never stored, so it cannot be re-sent from the database.
- **Admin accounts never come through this flow.** `Admin` is not accepted by `/auth/register`; those users are provisioned directly in Identity's database and have no profile.
