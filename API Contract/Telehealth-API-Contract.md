# AI Telehealth Platform — API Contract

**System Design Series · Document 4 of 4** (ERD → Architecture → Sequence Diagrams → **API Contract**)
**Stack:** ASP.NET Core 10 (Clean Architecture, CQRS/MediatR) + Flutter (Clean Architecture, BLoC)
**Status:** v9 — 🔁 microservices (README §1.1): the public contract is served by the **Gateway** and routed to six services (Section 1.5); behavior behind several endpoints changed (booking and refunds are now cross-service sagas, `GET /consultations/{appointmentId}` is composed by the Gateway), the cancel response now reports a *pending* refund, `JoinCall` gained the waiting state, and a new Section 7 documents the internal service-to-service APIs and the event envelope. Everything not mentioned here is unchanged for clients.

---

## How to read this document

This is the last design document before code. Every endpoint here is a direct implementation of a decision already locked in the first three documents — this file doesn't introduce new architecture, it just makes the wire format concrete: exact routes, request/response shapes, status codes, and who's allowed to call what.

Endpoints are grouped by feature area, matching the modules in the Architecture Document (`Auth`, `Appointments`, `Payments`, `Chat`, `Consultations`, `AI`, `Notifications`). The two endpoints with real branching complexity — `POST /appointments` and the Stripe webhook — get full detail sections because they implement the Sequence Diagrams exactly; the rest are documented more compactly since they're straightforward CRUD.

---

## 1. Conventions

### Base URL & versioning
```
https://api.telehealth.example.com/api/v1
```
All routes below are relative to this base.

### Authentication
Every endpoint except `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/forgot-password`, `POST /auth/reset-password`, `POST /auth/verify-email`, `POST /auth/resend-verification`, `GET /auth/password-policy`, and `POST /webhooks/stripe` requires:
```
Authorization: Bearer <access_token>
```
The access token is a JWT (see Requirements Document, Section 3.1 / Architecture Document, Section 16 — Auth Token Flow).

### Standard error response format
```json
{
  "type": "https://telehealth.example.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 400,
  "detail": "One or more fields are invalid.",
  "errors": {
    "scheduledStartUtc": ["Must be a future date/time."]
  },
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00"
}
```
Follows the [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457) shape (`application/problem+json`), which ASP.NET Core 10 supports natively via `ProblemDetails`. `errors` is present only for `400 Validation Failed` responses; other error types omit it.

### Standard status codes used throughout
| Code | Meaning | Used for |
|---|---|---|
| `200 OK` | Success, returning data | GET, and actions that don't create a resource |
| `201 Created` | Resource created | POST that creates something (returns `Location` header) |
| `202 Accepted` | Accepted, processing async | Not used in v1 — `AIJob` creation is internal, not client-facing async |
| `204 No Content` | Success, nothing to return | DELETE, actions that intentionally return no body |
| `400 Bad Request` | Validation failure | Malformed/invalid request body |
| `401 Unauthorized` | Missing/invalid/expired token | No valid JWT |
| `403 Forbidden` | Authenticated but not allowed | Resource-ownership failure (e.g. accessing another patient's appointment) |
| `404 Not Found` | Resource doesn't exist (or caller can't know it exists) | Invalid ID, or hiding existence from unauthorized callers |
| `409 Conflict` | State conflict | Slot no longer available, appointment already cancelled, etc. |
| `429 Too Many Requests` | Rate limit exceeded | AI endpoints (§3.5), Auth endpoints (§Security Deep-Dive), and global rate limiting |
| `502 Bad Gateway` | Upstream dependency failed | Stripe unreachable during PaymentIntent creation |

### Pagination
List endpoints use cursor-free offset pagination for v1 (data volumes are small enough that this is sufficient — no need for keyset pagination yet):
```
GET /appointments?page=1&pageSize=20
```
```json
{
  "items": [ /* ... */ ],
  "page": 1,
  "pageSize": 20,
  "totalCount": 47
}
```

### Idempotency headers
Two distinct headers are used for two distinct purposes — don't conflate them (see Sequence Diagrams, Document 3):
- `Idempotency-Key` — client-generated GUID, required on `POST /appointments`. Protects against duplicate appointment creation from a lost response.
- Stripe's own idempotency key is set **server-side** by the API when calling Stripe — Flutter never talks to Stripe's PaymentIntent creation endpoint directly.

---

### 1.5 Gateway, Routing and Service Ownership

Clients (both Flutter flavors and the Angular admin dashboard) talk **only to the Gateway**. The base URL in Section 1 is the Gateway's. The Gateway validates the JWT (RS256, keys from Identity's JWKS endpoint), applies the rate limits, injects an `X-Correlation-Id` header (returned to the client in every response, and included in error bodies as `traceId`), and routes by **exact path pattern**, not just prefix:

| Public route | Served by |
|---|---|
| `/auth/*`, `/auth/password-policy` | **Identity** |
| `GET/PUT /patients/me`, `GET/PUT /consultants/me`, `GET /consultants` (search), `POST /admin/consultants/{id}/verify` | **Profiles** |
| `PUT /consultants/me/availability`, `GET /consultants/{id}/availability`, `/appointments` (book, list, get, cancel), `/consultations/{appointmentId}/complete` | **Scheduling** |
| `GET /consultants/me/earnings`, `POST /consultants/me/payout`, `/consultants/me/stripe-onboarding*`, `/webhooks/stripe`, `/webhooks/regional`, `/admin/payout-ledger*` | **Payments** |
| `GET /appointments/{id}/messages`, `/notifications*`, `/hubs/telehealth` (WebSocket) | **Communication** |
| `/ai/*` | **AI** |
| `GET /consultations/{appointmentId}` | **Gateway composition** of Scheduling (consultation) + AI (summary) |

- `/internal/*` is **never routed** by the Gateway (Section 7).
- **Webhooks** enter through the Gateway but are verified by Payments (signature check happens in Payments, not at the Gateway).
- **New failure mode for clients:** when a downstream service is unreachable the Gateway returns `503` with `type: ".../errors/service-unavailable"` and a `Retry-After` header. Safe retries use the same `Idempotency-Key`.
- **Eventual consistency is visible in a few places** and is part of the contract: a freshly paid appointment may still read `PendingPayment` for a moment before `Confirmed` (clients should show a "confirming payment" state and poll or wait for the `AppointmentConfirmed` SignalR event); a freshly completed consultation may report `aiSummary.status = Pending` before the AI job even exists.

---

## 2. Endpoint Overview

| Method | Route | Auth | Purpose |
|---|---|---|---|
| POST | `/auth/register` | — | Register as Patient or Consultant |
| POST | `/auth/login` | — | Log in, receive access + refresh token |
| POST | `/auth/refresh` | — | Rotate refresh token, issue new access token |
| POST | `/auth/logout` | ✓ | Revoke refresh token |
| POST | `/auth/forgot-password` | — | Request password reset link (anti-enumeration) |
| POST | `/auth/reset-password` | — | Reset password using token |
| POST | `/auth/verify-email` | — | Verify email address |
| POST | `/auth/resend-verification` | — | Resend verification email (anti-enumeration) |
| POST | `/auth/change-password` | ✓ | Change password (invalidates all sessions) |
| GET | `/auth/password-policy` | — | Get password requirements (public) |
| GET | `/patients/me` | ✓ (Patient) | Get own patient profile |
| PUT | `/patients/me` | ✓ (Patient) | Update own patient profile |
| GET | `/consultants/me` | ✓ (Consultant) | Get own consultant profile |
| PUT | `/consultants/me` | ✓ (Consultant) | Update own consultant profile |
| GET | `/consultants` | ✓ | Search verified consultants by specialty |
| GET | `/consultants/{id}/availability` | ✓ | Get bookable slots (converted to caller's local time) |
| PUT | `/consultants/me/availability` | ✓ (Consultant) | Set weekly availability |
| GET | `/consultants/me/earnings` | ✓ (Consultant) | Get earnings/payout summary (provider-aware, see full detail below) |
| POST | `/consultants/me/stripe-onboarding` | ✓ (Consultant) | Create/resume Stripe Connect KYC onboarding *(Stripe path only)* |
| GET | `/consultants/me/stripe-onboarding-status` | ✓ (Consultant) | Check Stripe KYC completion status *(Stripe path only)* |
| POST | `/consultants/me/payout` | ✓ (Consultant) | Instant payout *(Stripe path only, optional)* |
| POST | `/appointments` | ✓ (Patient) | Book an appointment *(full detail below)* |
| GET | `/appointments/{id}` | ✓ | Get appointment details |
| GET | `/appointments` | ✓ | List own appointments |
| POST | `/appointments/{id}/cancel` | ✓ | Cancel an appointment |
| POST | `/webhooks/stripe` | Stripe signature | Payment confirmation — Stripe path *(full detail below)* |
| POST | `/webhooks/regional` | Regional gateway signature | Payment confirmation — Regional path (Paymob/PayTabs); same atomicity pattern as the Stripe webhook, different signature scheme per provider |
| POST | `/consultations/{appointmentId}/complete` | ✓ (Consultant) | Mark consultation complete, trigger AI summary |
| GET | `/consultations/{appointmentId}` | ✓ | Get consultation details + AI summary (if ready) |
| GET | `/appointments/{id}/messages` | ✓ | Get chat history for an appointment |
| POST | `/ai/symptom-check` | ✓ (Patient) | Get AI-suggested specialty from symptoms |
| GET | `/notifications` | ✓ | List own notifications |
| POST | `/notifications/{id}/read` | ✓ | Mark a notification read |
| POST | `/notifications/device-token` | ✓ | Register FCM device token |
| DELETE | `/notifications/device-token` | ✓ | Unregister FCM device token |
| GET | `/admin/payout-ledger` | ✓ (Admin) | List pending payouts, grouped by consultant *(v1.5)* |
| POST | `/admin/payout-ledger/settle` | ✓ (Admin) | Confirm a consultant's payout batch as paid *(v1.5)* |
| POST | `/admin/consultants/{id}/verify` | ✓ (Admin) | Verify a consultant profile *(v1.5)* |

**SignalR Hub** (`/hubs/telehealth`) — see Section 5.

---

## 3. Detailed Contracts — Complex Endpoints

### 3.1 `POST /appointments`

Implements the full flow from Sequence Diagrams, Document 3, Diagram 1.

**Headers:**
```
Authorization: Bearer <token>
Idempotency-Key: <client-generated GUID>
Content-Type: application/json
```

**Request:**
```json
{
  "consultantId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "scheduledStartUtc": "2026-08-20T09:00:00Z"
}
```

**Validation:**
| Field | Rule |
|---|---|
| `consultantId` | Required, must reference a verified (`IsVerified = true`) consultant |
| `scheduledStartUtc` | Required, must be in the future, must align to the 30-minute grid |

**Response — `201 Created`:**
```json
{
  "appointmentId": "b3f1...",
  "status": "PendingPayment",
  "scheduledStartUtc": "2026-08-20T09:00:00Z",
  "consultantId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "payment": {
    "clientSecret": "pi_3P.....secret_...."
  }
}
```

**Response — `409 Conflict`** (slot taken, or patient overlap — the filtered unique index violation surfaces here):
```json
{
  "type": ".../errors/slot-unavailable",
  "title": "Slot No Longer Available",
  "status": 409,
  "detail": "This time slot was booked by another patient, or you already have an appointment at this time."
}
```

**Response — `502 Bad Gateway`** (PaymentIntent creation failed — Appointment stays `PendingPayment`, retry with the same `Idempotency-Key`):
```json
{
  "type": ".../errors/payment-initialization-failed",
  "title": "Payment Initialization Failed",
  "status": 502,
  "detail": "Could not initialize payment. Please retry with the same request."
}
```

**Idempotent retry behavior (🔁 simplified by the service split — see Sequence Diagrams, Diagram 1):**
- Scheduling gets or creates the appointment **by `Idempotency-Key`**, then **always** calls Payments' idempotent "create or get payment" with the same key. There is no longer a branch on "does a `PaymentIntent` exist": Payments returns the existing payment (re-retrieving the `clientSecret` from the provider, since it is never persisted) or creates it.
- The `status` field reflects the appointment's *current* state, so a retry after the payment succeeded returns `Confirmed` once Scheduling has processed `PaymentSucceeded`, or `PendingPayment` if that event has not been processed yet.
- If Payments is unreachable the response is `503` (nothing half-created on the payment side); the appointment stays `PendingPayment` and the retry resumes cleanly.

---

### 3.2 `POST /webhooks/stripe`

> 🔁 Routed by the Gateway to the **Payments** service, which verifies the signature and runs the whole webhook (dedup insert, `Payment = Paid`, ledger entry, outbox row) as one local transaction. The appointment is confirmed afterwards, when Scheduling consumes `PaymentSucceeded`. The request/response contract below is unchanged for the provider.

Implements Sequence Diagrams, Document 3, Diagram 1 (webhook portion) **and** refund confirmation. **Not a normal client endpoint** — called by Stripe, authenticated via signature, not JWT.

**Headers:**
```
Stripe-Signature: t=...,v1=...
Content-Type: application/json
```

**Request:** raw Stripe event payload (unmodified, needed for signature verification).

**Behavior:**
1. Verify `Stripe-Signature` against the raw body. Invalid signature → `400`, event discarded, nothing written.
2. Attempt `INSERT` into `StripeWebhookEvents` with the event's `StripeEventId`. Constraint violation → event already processed → `200` immediately, no further action.
3. New event → process based on event type:
   - **`payment_intent.succeeded`** (🔁 one transaction **inside Payments**): `Payment.Status = Paid`, Regional path `PayoutLedgerEntry`, outbox row `PaymentSucceeded`. Commit. Then, asynchronously: Scheduling sets `Appointment = Confirmed`, and Communication creates the notification and broadcasts to the patient.
   - **`charge.refunded`** (🔁 one transaction inside Payments): `Payment.RefundStatus = Succeeded`, `Payment.RefundedAt = Now`, outbox row `RefundSucceeded`. Commit. Communication then notifies the patient ("Your refund has been processed") and broadcasts.

**Response — `200 OK`** in all "handled" cases (including duplicates) — Stripe interprets anything other than `2xx` as "redeliver later," which is only desired for genuine processing failures, not duplicates.
```json
{ "received": true }
```

**Response — `400 Bad Request`** — signature verification failed.

---

### 3.3 `POST /consultations/{appointmentId}/complete`

> 🔁 Served by **Scheduling**. The `ConsultationCompleted` event then drives the AI service (job creation) and Communication (state update); the `200` is returned as soon as the completion and its outbox row commit.

Implements Sequence Diagrams, Document 3, Diagram 3.

**Authorization:** caller must be the Consultant on this appointment (resource ownership), and `Appointment.Status` must be `InProgress`.

**Request:** empty body.

**Response — `200 OK`** (returned immediately — the AI summary is not ready yet, generated asynchronously):
```json
{
  "consultationId": "c4a2...",
  "status": "Completed",
  "aiSummaryStatus": "Pending"
}
```

**Response — `403 Forbidden`** — caller is not the consultant for this appointment.
**Response — `409 Conflict`** — appointment isn't `InProgress` (e.g. already completed, or never started).

---

### 3.4 `GET /consultations/{appointmentId}`

> 🔁 **Composed by the Gateway** from Scheduling (consultation) and AI (summary). Between completion and the AI job being created, the AI service has no record yet, and the Gateway reports `aiSummary.status = "Pending"` instead of failing. If the AI service is down the consultation data is still returned with `aiSummary.status = "Unavailable"`.

Poll or fetch-on-notification to retrieve the AI summary once ready.

**Response — `200 OK`:**
```json
{
  "consultationId": "c4a2...",
  "status": "Completed",
  "startedAt": "2026-08-20T09:00:00Z",
  "endedAt": "2026-08-20T09:28:00Z",
  "aiSummary": {
    "status": "Completed",
    "chiefComplaint": "Persistent headache, 3 days",
    "keyPoints": ["...", "..."],
    "recommendations": ["..."],
    "redFlags": [],
    "disclaimer": "This summary is AI-generated and not a substitute for professional medical judgment."
  }
}
```
If `AIJob` hasn't completed yet, `aiSummary.status` is `"Pending"` or `"Processing"` and the other fields are omitted. If it failed permanently (`MaxRetries` reached), `aiSummary.status` is `"Failed"`.

---

## 4. Compact Contracts — Remaining Endpoints

### Auth

**`POST /auth/register`**
```json
// Request
{ "email": "...", "password": "...", "role": "Patient" }
// Response 201
{ "userId": "...", "role": "Patient", "emailConfirmed": false }
```
`role` is immutable after registration (Requirements §3.1 — mutual exclusivity enforcement). 🔁 Registration commits the `User` and an outbox row `UserRegistered` in the Identity database; **Profiles creates the matching empty profile when it consumes the event** (idempotent on `userId`). The invariant "every `User` has exactly one matching profile" is therefore *eventually* true, and `GET /patients/me` / `GET /consultants/me` create a missing empty profile on demand (role taken from the JWT), so the client never observes the gap (Sequence Diagrams, Diagram 11). The profile starts empty/minimal (e.g. `ConsultantProfile.IsVerified = false`, no specialty/bio yet) and is filled in via `PUT /patients/me` / `PUT /consultants/me` afterward.

**Email verification:** `EmailConfirmed` starts `false`. A verification email is sent automatically on registration. The user cannot book appointments or make payments until `EmailConfirmed = true`. `POST /auth/forgot-password` will not send a reset email to unverified addresses (but still returns the same 200 response to prevent enumeration).

**`POST /auth/login`**
```json
// Request
{ "email": "...", "password": "..." }
// Response 200
{ "accessToken": "eyJ...", "refreshToken": "8f3e...", "expiresIn": 3600 }
```
**Account lockout:** After 5 consecutive failed attempts, the account is locked for 15 minutes. The error response remains generic (`401 Unauthorized`) regardless of whether the password is wrong, the account is locked, or the email doesn't exist — this prevents user enumeration and credential stuffing.

**`POST /auth/refresh`**
```json
// Request
{ "refreshToken": "8f3e..." }
// Response 200
{ "accessToken": "eyJ...", "refreshToken": "9a1c...", "expiresIn": 3600 }
```
Server hashes the incoming token and compares against `RefreshTokens.TokenHash` (never stores/compares raw — Requirements §5 security note). **Rotation:** every refresh issues a new token and revokes the old one. **Reuse detection:** if a revoked token is used again, the entire token family is invalidated (all refresh tokens for that login session are deleted) — this indicates theft. The response is always generic `401 Unauthorized` regardless of the failure reason (expired, revoked, or reuse detected) to prevent information leakage.

**`POST /auth/logout`**
```json
// Request
{ "refreshToken": "8f3e..." }
// Response 204 No Content
```
The `Authorization: Bearer <accessToken>` header alone doesn't identify *which* refresh token to revoke — a user could have more than one active session/device in the future (Architecture Document, Section 21 notes richer `RefreshToken` fields like `DeviceId` as a deliberate v2 addition; v1 doesn't track multiple sessions explicitly, but the revocation mechanism still needs the specific token). The server hashes the incoming `refreshToken` and looks up `RefreshTokens.TokenHash` (same comparison as `/auth/refresh`), then sets `RevokedAt`. `204` regardless of whether the token was found/already revoked — logout is idempotent from the client's perspective.

#### `POST /auth/forgot-password`
```json
// Request
{ "email": "user@example.com" }

// Response 200 (identical regardless of email existence — anti-enumeration)
{
  "message": "If this email is registered, you will receive a password reset link shortly."
}
```
**Rate limit:** 3 requests/hour per IP. **Timing-safe:** response delay is normalized to prevent timing attacks (same approximate duration whether email exists or not).

#### `POST /auth/reset-password`
```json
// Request
{
  "email": "user@example.com",
  "token": "raw-token-from-email",
  "newPassword": "NewSecurePass456!"
}

// Response 200
{ "message": "Password reset successful. Please log in again." }

// Response 400
{
  "type": ".../errors/invalid-token",
  "title": "Invalid or Expired Token",
  "status": 400,
  "detail": "The reset token is invalid, expired, or already used."
}
```
**Post-reset action:** All `RefreshTokens` for this user are deleted (forced re-login on all devices). Token is 256-bit random, SHA256-hashed in DB, single-use, 1-hour expiry.

#### `POST /auth/verify-email`
```json
// Request
{ "email": "user@example.com", "token": "raw-token-from-email" }

// Response 200
{ "emailConfirmed": true }

// Response 400
{
  "type": ".../errors/invalid-verification-token",
  "title": "Invalid or Expired Verification Token",
  "status": 400
}
```

#### `POST /auth/resend-verification`
```json
// Request
{ "email": "user@example.com" }

// Response 200 (identical regardless of email existence — anti-enumeration)
{ "message": "If this email is registered and unverified, a new link has been sent." }
```
**Rate limit:** 3 requests/hour per IP.

#### `POST /auth/change-password`
```json
// Request
{
  "currentPassword": "OldPass123!",
  "newPassword": "NewSecurePass456!"
}

// Response 200
{ "message": "Password changed successfully. Please log in again." }

// Response 400 (current password wrong)
{
  "type": ".../errors/validation-failed",
  "title": "Validation Failed",
  "status": 400,
  "errors": { "currentPassword": ["Current password is incorrect."] }
}

// Response 400 (new password fails policy)
{
  "type": ".../errors/validation-failed",
  "title": "Validation Failed",
  "status": 400,
  "errors": { "newPassword": ["Password must be at least 12 characters..."] }
}
```
**Post-change action:** All `RefreshTokens` for this user are deleted (forced re-login on all devices). Transactional: `UPDATE password` + `DELETE refresh tokens` in single DB transaction.

#### `GET /auth/password-policy`
```json
// Response 200 (public — no auth needed)
{
  "minLength": 12,
  "maxLength": 128,
  "requiredCharacterTypes": 3,
  "allowedSpecialCharacters": "!@#$%^&*()_+-=[]{}|;:,.<>?"
}
```
Flutter calls this on registration/change-password screens to display requirements before user starts typing.

---

### Profiles

**`GET /patients/me`**
```json
// Response 200
{
  "userId": "...",
  "healthProfile": {
    "heightCm": 175,
    "weightKg": 70.5,
    "bloodType": "APositive",
    "smokingStatus": "Never",
    "allergies": ["Penicillin", "Peanuts"],
    "chronicConditions": ["Hypertension"],
    "currentMedications": ["Lisinopril 10mg"],
    "bmi": 23.0
  },
  "contactDetails": "+20 123 456 7890"
}
```
`healthProfile` may be `null` if the patient has not provided health data yet. `bmi` is computed server-side from `heightCm` and `weightKg` when both are present.

**`PUT /patients/me`**
```json
// Request
{
  "healthProfile": {
    "heightCm": 175,
    "weightKg": 70.5,
    "bloodType": "APositive",
    "smokingStatus": "Never",
    "allergies": ["Penicillin", "Peanuts"],
    "chronicConditions": ["Hypertension"],
    "currentMedications": ["Lisinopril 10mg"]
  },
  "contactDetails": "+20 123 456 7890"
}

// Response 200
{
  "userId": "...",
  "healthProfile": { /* ... */ },
  "contactDetails": "+20 123 456 7890"
}
```
**Validation rules:**

| Field | Rule |
|---|---|
| `healthProfile.heightCm` | Optional. If provided, must be 50–300. |
| `healthProfile.weightKg` | Optional. If provided, must be 2.0–500.0. |
| `healthProfile.bloodType` | Optional. Enum: `Unknown`, `APositive`, `ANegative`, `BPositive`, `BNegative`, `ABPositive`, `ABNegative`, `OPositive`, `ONegative`. |
| `healthProfile.smokingStatus` | Optional. Enum: `Unknown`, `Never`, `Former`, `Current`. |
| `healthProfile.allergies` | Optional. Array of strings. Max 50 items. Each item max 100 chars. |
| `healthProfile.chronicConditions` | Optional. Array of strings. Max 50 items. Each item max 100 chars. |
| `healthProfile.currentMedications` | Optional. Array of strings. Max 50 items. Each item max 200 chars. |
| `contactDetails` | Optional. Max 500 chars. |

**Behavior:** `PUT` replaces the entire `healthProfile` object (same full-replace semantics as other v1 endpoints). Sending `healthProfile: null` clears all health data. Sending `healthProfile: {}` with all nulls keeps the object but clears all fields.

**`GET /consultants/me`** / **`PUT /consultants/me`** — same pattern. `IsVerified` is **read-only** via this endpoint — set only via `POST /admin/consultants/{id}/verify` (Admin section below), never through a client-facing field on this endpoint.

> **⚠️ `timeZoneId` and `country` are both required for consultants.** The `PUT /consultants/me` request must include a valid IANA timezone ID (e.g., `"Africa/Cairo"`, `"Asia/Riyadh"`) and an ISO country code (e.g., `"EG"`, `"SA"`, `"AE"`). While both fields are technically optional in the request body (to allow partial updates of other fields), the consultant **cannot** set availability until `timeZoneId` is populated, and **cannot receive bookings/payments** until `country` is populated — `country` is what routes the consultant's `Payment` records to `IPaymentProvider.Stripe` or `IPaymentProvider.Regional` (README §3.3.1). Missing `country` at booking time is a `409` (`type: ".../errors/consultant-country-not-set"`), not a silent default.

**`POST /consultants/me/stripe-onboarding`** *(Stripe path only — README §3.3.3)*
```json
// Request: empty body
// Response 200
{ "onboardingUrl": "https://connect.stripe.com/setup/e/acct_.../..." }
```
Creates a Stripe Connect Express account for this consultant if one doesn't exist yet (🔁 `ConsultantPaymentAccounts.StripeConnectAccountId` in the **Payments** database, set on first call), and returns a fresh onboarding URL for Stripe's hosted KYC flow. Returns `409` (`type: ".../errors/regional-provider-no-onboarding"`) if the consultant's country routes through `IPaymentProvider.Regional` — there is no Stripe onboarding concept on that path at all.

**`GET /consultants/me/stripe-onboarding-status`** *(Stripe path only)*
```json
// Response 200
{ "complete": false, "requirementsOutstanding": ["individual.verification.document", "external_account"] }
```
Reflects Stripe's own `requirements` object for the connected account (via `GET /v1/accounts/{id}`) — `complete` mirrors `ConsultantPaymentAccounts.StripeOnboardingComplete` (Payments), which is updated by a webhook (`account.updated`) when Stripe confirms all requirements are satisfied, not polled synchronously on every call to this endpoint.

> **⚠️ Booking precondition:** `POST /appointments` for a Stripe-path consultant checks `PaymentAccountReady` in Scheduling's local `ConsultantSnapshot` (fed by Payments events) before allowing the booking, and Payments re-checks it as defence in depth when the payment is created. Returns `409` (`type: ".../errors/consultant-onboarding-incomplete"`) otherwise — a patient should never be able to pay into a consultant account that can't yet receive a payout.

**`GET /consultants?specialty=Cardiology&page=1`** — public-to-authenticated search, returns only `IsVerified = true` consultants.
```json
{
  "items": [
    { "consultantId": "...", "name": "...", "specialty": "Cardiology", "bio": "..." }
  ],
  "page": 1, "pageSize": 20, "totalCount": 8
}
```

**`GET /consultants/{id}/availability?fromUtc=...&toUtc=...`**
```json
{
  "slots": [
    { "scheduledStartUtc": "2026-08-20T09:00:00Z" },
    { "scheduledStartUtc": "2026-08-20T09:30:00Z" }
  ]
}
```
Computed server-side as `Weekly Availability − Existing Active Appointments` (Requirements §3.2), returned in UTC — Flutter converts to local display time.

**`PUT /consultants/me/availability`**
```json
{
  "slots": [
    { "dayOfWeek": 1, "startTime": "09:00", "endTime": "13:00" }
  ]
}
```
> **⚠️ Deliberately *not* `startTimeUtc`/`endTimeUtc` — this must be the consultant's local wall-clock time.** A recurring weekly rule like "Monday 09:00–13:00" only makes sense expressed in the consultant's own timezone; storing a fixed UTC offset for a *recurring* rule breaks the moment DST shifts, since the UTC equivalent of "9am Cairo time" isn't constant year-round. The server converts using `ConsultantProfile.TimeZoneId` at the point of computing actual bookable slots — the conversion happens on read (`GET /consultants/{id}/availability`, which *does* return UTC, per Requirements §3.2's rule that the backend always returns UTC to clients), not on write. `AvailabilitySlots.StartTimeUtc`/`EndTimeUtc` in the ERD remain UTC columns internally — but that's the *stored, computed* representation for a given date, not what this endpoint accepts as input.

**Precondition:** `ConsultantProfile.TimeZoneId` must be set. If null:

**Response — `409 Conflict`:**
```json
{
  "type": ".../errors/timezone-required",
  "title": "Timezone Required",
  "status": 409,
  "detail": "You must set your timezone in your profile before setting availability."
}
```

Replaces the full weekly schedule (simplest correct semantics for v1 — no partial-update merge logic to get wrong).

---

**`GET /consultants/me/earnings`**
```json
// Response 200 — Stripe path (e.g. Saudi Arabia)
{
  "currency": "SAR",
  "provider": "Stripe",
  "totalGrossEarnings": 5625.00,
  "platformCommissionRate": 0.20,
  "platformCommissionAmount": 1125.00,
  "netEarnings": 4500.00,
  "providerFees": 168.75,
  "finalPayout": 4331.25,
  "completedPaidConsultations": 10,
  "refundedConsultations": 2,
  "pendingPayout": 1875.00,
  "nextPayoutDate": "2026-09-07T00:00:00Z",
  "minimumPayoutThreshold": 190.00
}
```
```json
// Response 200 — Regional path (e.g. Egypt)
{
  "currency": "EGP",
  "provider": "Regional",
  "totalGrossEarnings": 15000.00,
  "platformCommissionRate": 0.20,
  "platformCommissionAmount": 3000.00,
  "netEarnings": 12000.00,
  "providerFees": 300.00,
  "finalPayout": 11700.00,
  "completedPaidConsultations": 10,
  "refundedConsultations": 2,
  "pendingLedgerAmount": 4500.00,
  "settlementMethod": "manual"
}
```
**Calculation (identical logic on both paths, computed entirely in `Payment.Currency` — never converted to USD):**
- `totalGrossEarnings` = SUM(`Payments.Amount`) where `Status = Paid` AND `RefundStatus != Succeeded`, grouped by `Currency` — if a consultant somehow has payments in more than one currency (shouldn't normally happen given `Country` is fixed per profile), this endpoint returns the primary/only currency in use; multi-currency aggregation is not a v1 concern.
- `platformCommissionAmount` = `totalGrossEarnings` × `platformCommissionRate` (20%, README §3.3.1)
- `netEarnings` = `totalGrossEarnings` − `platformCommissionAmount`
- `providerFees` = `SUM(Payment.ProviderFee)` — the **actual** fee amount recorded on each `Payment` from the provider's own reporting (README §3.3.4), not an estimated percentage formula. Populated by `RecordProviderFee` when the provider reports it (Stripe: via the balance transaction linked to the `PaymentIntent`, typically shortly after the webhook fires — see the timing note in README §3.3.4). Until that value is recorded for a given payment, it contributes `0` to this sum rather than an estimate, meaning `providerFees` can under-report by a small, self-correcting margin for very recently paid appointments — acceptable for v1, not treated as a bug.
- `finalPayout` = `netEarnings` − `providerFees`
- **Stripe path:** `pendingPayout` = amount accumulated in the Stripe Connect balance not yet transferred; `nextPayoutDate` = next Monday 00:00 UTC; `minimumPayoutThreshold` is looked up per-currency (README §3.3.1 — never a flat USD figure converted on the fly).
- **Regional path:** `pendingLedgerAmount` = SUM(`PayoutLedgerEntries.AmountOwed`) where `Status = Pending` for this consultant; `settlementMethod` is always `"manual"` — there is no automatic schedule to report.

**Payout schedule:**
- **Stripe path:** automatic weekly transfer (Mondays, 00:00 UTC) to the consultant's linked bank account, subject to that currency's minimum threshold.
- **Regional path:** no automatic schedule. Settlement happens when an admin confirms a bank transfer via the Admin Dashboard (Section "Admin" below) and marks the relevant `PayoutLedgerEntries` as `Paid`.

---

### Appointments

**`GET /appointments/{id}`** — `403` if caller is neither the patient nor the consultant on this appointment (resource ownership, Requirements §3.1).

> **⚠️ No-Show Policy Note:** Once an appointment is marked `NoShow` (automatically by the background job 15 minutes after scheduled time), it is **final**. There is no appeal, no manual override, and no reactivation. Both `JoinCall` and `SendMessage` will reject with `409 Conflict`. See Requirements §3.2.2 for the complete fault attribution and refund rules.

**`GET /appointments?status=Confirmed&page=1`** — lists the caller's own appointments (as patient or consultant, whichever role they have).

**`POST /appointments/{id}/cancel`** *(Scheduling decides the cancellation; Payments performs the refund asynchronously)*
> **See Requirements §3.2.1 for the complete Refund Policy table.** The following is the API implementation of that policy.

```json
// Request
{ "reason": "Schedule conflict" }
// Response 200 — cancelled, refund-eligible (more than 24h before)
{
  "appointmentId": "...",
  "status": "Cancelled",
  "refund": {
    "eligible": true,
    "status": "Pending",
    "message": "Refund requested. You will receive confirmation shortly."
  }
}

// Response 200 — cancelled WITHOUT refund (within 24h window)
{
  "appointmentId": "...",
  "status": "Cancelled",
  "refund": null,
  "message": "Appointment cancelled. Cancellation within 24 hours is not eligible for refund."
}
```
`403` if not a participant. `409` if not in `Confirmed` state (can't cancel something already `Completed`/`Cancelled`/`PendingPayment`). `503` if Scheduling itself is unavailable (a Payments outage does **not** block cancellation).

**What happens (🔁 two services, no shared transaction — Sequence Diagrams, Diagram 8):**
1. **Scheduling** (one local transaction): `Appointment = Cancelled` (+ reason, `cancelledBy`, `cancelledAt`) and an outbox row `AppointmentCancelled { refundEligible }`. The `24h` rule (`Now() < ScheduledStartUtc - 24h`) is evaluated **once, here**, and carried in the event.
2. **Payments** (on the event, idempotent): creates the provider refund (`POST /v1/refunds` on Stripe, the equivalent on the regional gateway) and sets `RefundStatus = Pending` + stores the refund id. On the Regional path the `PayoutLedgerEntry` moves to `Refunded` **in the same Payments transaction**.
3. The provider's `charge.refunded` webhook later sets `RefundStatus = Succeeded` + `RefundedAt`.

`refund.status = "Pending"` in the response means *refund requested*, not *refund confirmed*. A failed refund is not returned here; it arrives later as a `RefundFailed` notification and is handled by support.


**Response — `409 Conflict`** (cancellation window expired — Requirements §8's fixed rule: free cancellation up to 24h before the appointment):
```json
{
  "type": ".../errors/cancellation-window-expired",
  "title": "Cancellation Window Expired",
  "status": 409,
  "detail": "Appointments can only be cancelled more than 24 hours before the scheduled time."
}
```
Server-side check: `409` when `Now() > ScheduledStartUtc - 24h`. Treated as a `409` (state/business-rule conflict) rather than `400` (malformed request) — the request itself is well-formed; it's the *current moment relative to the appointment* that makes it invalid, the same category as "slot no longer available.""

---

### Chat

**`GET /appointments/{id}/messages?page=1`** — REST endpoint for chat **history**; real-time delivery is SignalR only (Section 5). `403` if caller isn't a participant (Requirements §3.4 — chat authorization rule).
```json
{
  "items": [
    { "senderId": "...", "content": "...", "messageType": "Text", "sentAt": "...", "readAt": null }
  ],
  "page": 1, "pageSize": 50, "totalCount": 12
}
```

---

### AI

**`POST /ai/symptom-check`**
```json
// Request
{ "symptoms": "Persistent headache for 3 days, worse in the morning" }
// Response 200
{
  "suggestedSpecialty": "Neurology",
  "keyPoints": ["..."],
  "disclaimer": "This is not a medical diagnosis. Consult a specialist.",
  "recommendedConsultants": [
    {
      "consultantId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "Dr. Ahmed Hassan",
      "specialty": "Neurology",
      "bio": "Board-certified neurologist with 10+ years experience...",
      "isVerified": true
    }
  ]
}
```
**How it works:**
1. LLM analyzes symptoms → returns suggested specialty.
2. Backend queries `ConsultantProfiles` where `Specialty = suggestedSpecialty` AND `IsVerified = true`.
3. Returns up to 5 matching consultants (v1: random shuffle within matched set; v2: ranked by ratings/experience).
4. Patient can tap a consultant to go directly to booking.

Rate-limited (Requirements §3.5 — 10 requests/minute/user). `429 Too Many Requests` on limit exceeded. Synchronous — unlike consultation summaries, symptom-checking has no persisted job/context, so there's nothing to make async.

> **⚠️ Privacy:** The LLM prompt includes only the symptom description. Patient identity (name, email, health profile) is **never** sent to the LLM.

---

### Notifications

**`GET /notifications?unreadOnly=true&page=1`**
```json
{
  "items": [
    { "id": "...", "type": "AppointmentConfirmed", "data": { "appointmentId": "..." }, "isRead": false, "createdAt": "..." }
  ],
  "page": 1, "pageSize": 20, "totalCount": 3
}
```

**`POST /notifications/{id}/read`** → `204 No Content`.

**`POST /consultants/me/payout`** *(v1 minimal — optional, Stripe path only)*
```json
// Request: empty body
// Response 200
{
  "amount": 150.00,
  "currency": "SAR",
  "status": "Initiated",
  "estimatedArrival": "2026-09-02T12:00:00Z"
}
```
Requests an **instant payout** outside the weekly schedule. Stripe fee: 1% of amount (max, in the local currency, equivalent to Stripe's cap for that currency — not a flat $10 assumed across currencies). Only available if consultant balance exceeds that currency's minimum threshold. Returns `409 Conflict` if balance is below threshold, if the Stripe Connect account isn't fully onboarded (KYC incomplete), or **if `ConsultantProfile.Country` routes through the Regional provider** — there is no instant-payout equivalent on that path; the response in that case is `409` with `type: ".../errors/instant-payout-not-supported"`.

> **⚠️ v1 note:** This endpoint is optional and Stripe-path-only. The weekly automatic payout is the primary mechanism on that path. Instant payout can be deferred to v2 if implementation complexity is high. The Regional path has no equivalent — its only settlement mechanism is the manual Admin Dashboard flow below.

---

### Admin *(v1.5 — minimal scope, README §3.3.2)*

Endpoints in this section require an `Admin` role. **v1 has no self-service admin registration** — `Admin` exists as a `UserRole` value (README §3.1/ERD §Users.Role — added v1.7) but is never reachable via `POST /auth/register`, which only accepts `Patient`/`Consultant` (validated explicitly, not just undocumented). Admin `User` rows are provisioned directly in the database. An Admin has no `ConsultantProfile` or `PatientProfile` row — this is consistent with, not an exception to, the Patient/Consultant mutual-exclusivity rule, since Admin was never part of that either-or.

**`GET /admin/payout-ledger?status=Pending&page=1`**
```json
{
  "items": [
    {
      "consultantId": "...",
      "consultantName": "...",
      "currency": "EGP",
      "totalOwed": 4500.00,
      "entryCount": 3
    }
  ],
  "page": 1, "pageSize": 20, "totalCount": 12
}
```
Grouped by consultant + currency (README §3.3.2) — an admin settles one consultant's accumulated balance at a time, not individual `PayoutLedgerEntries` rows one by one.

**`POST /admin/payout-ledger/settle`**
```json
// Request
{ "consultantId": "...", "currency": "EGP" }
// Response 200
{ "settledCount": 3, "settledAmount": 4500.00, "settledAt": "2026-09-02T10:00:00Z" }
```
Marks every `Pending` `PayoutLedgerEntry` for that consultant/currency pair as `Paid`, stamped with `SettledByAdminUserId` and `SettledAt`. This is a **confirmation that a bank transfer already happened outside the system** — this endpoint does not itself move any money.

**`POST /admin/consultants/{id}/verify`** → `204 No Content`.
Sets `ConsultantProfile.IsVerified = true`. Replaces the direct-DB-edit approach from earlier design documents with an actual audited action (matches README §3.3.2's decision to give manual verification a UI instead of requiring DB access).

**`POST /notifications/device-token`**
```json
// Request
{
  "token": "fcm-device-token-from-flutter-firebase-messaging",
  "platform": "android" // or "ios"
}
// Response 204 No Content
```
Called by Flutter after obtaining the FCM token from `FirebaseMessaging.instance.getToken()`. The backend stores the token in `UserDeviceTokens` (unique per user + platform). Multiple devices per user are supported (e.g., phone + tablet). Tokens are updated on every app launch (idempotent — same token = no-op, new token = replace old).

**`DELETE /notifications/device-token`**
```json
// Request
{ "token": "fcm-device-token" }
// Response 204 No Content
```
Called on logout or when the user disables push notifications. Removes the token from `UserDeviceTokens`.

> **⚠️ Dual-channel delivery:** When a notification-worthy event occurs (e.g., appointment confirmed), the backend:
> 1. Persists the `Notification` record.
> 2. Sends via **SignalR** if the user is connected (in-app real-time).
> 3. Sends via **FCM** to all registered device tokens (background/closed app).
> SignalR and FCM are independent — if SignalR fails, FCM still delivers; if FCM fails, SignalR still delivers. The user sees the notification via whichever channel reaches them first.

---

## 5. SignalR Hub Contract (`/hubs/telehealth`)

> 🔁 The hub is served by the **Communication** service; the Gateway proxies the WebSocket. Chat authorization uses Communication's local `AppointmentAccess` replica, while `JoinCall` asks **Scheduling** synchronously (Section 7) because it writes arrival timestamps and may start the call.

Implements Sequence Diagrams, Document 3, Diagrams 2 (WebRTC signaling) and the chat delivery side of Diagram 1's "persist first, notify second" pattern. Connection requires the same JWT (`Authorization: Bearer` on the connection handshake).

### Client → Server methods

| Method | Payload | Behavior |
|---|---|---|
| `SendMessage` | `{ appointmentId, content }` | Validates sender is a participant (Requirements §3.4), persists to `ChatMessages`, then broadcasts |
| `JoinCall` | `{ appointmentId }` | Authorization, state validation, arrival timestamps and call start are decided by **Scheduling** through a synchronous internal call (Sequence Diagrams, Diagram 2). Rejected if the caller is not a participant, the status is not in `{Confirmed, InProgress}`, or the appointment is `NoShow` ("This appointment has been marked as no-show and cannot be joined"). If the consultant is still `InProgress` in another consultation the caller receives a **waiting** result (not an error): a `ConsultantRunningBehind` event, then `ConsultantReady` when the prior consultation completes, after which the client re-invokes `JoinCall` (idempotent). `Consultation.StartedAt` and `Appointment = InProgress` are set only when **both** participants have joined. |
| `SendSignal` | `{ appointmentId, type: "offer"\|"answer"\|"ice-candidate", payload }` | Validates participant + `Appointment.Status ∈ {Confirmed, InProgress}`, then relays SDP/ICE data to the other participant — Hub never inspects or stores payload contents |
| `LeaveCall` | `{ appointmentId }` | Notifies the other participant the call ended |

### Server → Client events

| Event | Payload | When |
|---|---|---|
| `MessageReceived` | `{ senderId, content, messageType, sentAt }` | After a chat message is persisted |
| `IncomingCall` | `{ appointmentId, fromUserId }` | When the other participant calls `JoinCall` |
| `ConsultantRunningBehind` | `{ appointmentId }` | The patient's `JoinCall` arrived while the consultant is still in a prior consultation (waiting state) |
| `ConsultantReady` | `{ appointmentId }` | The prior consultation completed. The waiting patient's client should call `JoinCall` again |
| `SignalReceived` | `{ type, payload }` | Relayed SDP/ICE from the other participant |
| `CallEnded` | `{ appointmentId }` | Other participant left or connection dropped |
| `AppointmentConfirmed` | `{ appointmentId }` | After Communication consumes `AppointmentConfirmed` from Scheduling and persists the notification (Section 3.2 flow) |
| `ConsultationSummaryReady` | `{ appointmentId, consultationId }` | After Communication consumes `ConsultationSummaryReady` from the AI service and persists the notification (Sequence Diagrams, Diagram 3) |
| `NotificationCreated` | `{ notificationId, type, data }` | General-purpose event mirroring any new row in `Notifications` |

**Rejection path:** if `JoinCall` fails authorization/state validation, the server does not raise `IncomingCall` for the other party — the caller instead receives a method-level error via SignalR's built-in invocation exception (no separate "rejected" event needed, since only the caller who gets rejected needs to know).

### `SendMessage` validation rules

Same rejection pattern as `JoinCall` — validation failures return a method-level SignalR invocation exception to the sender, no `MessageReceived` is broadcast:

| Rule | Detail |
|---|---|
| `content` | Required, non-empty after trimming |
| `content` max length | 2000 characters (arbitrary but concrete v1 ceiling — prevents pathological payloads before encryption/storage) |
| `messageType` | Server-set to `Text` for this method; `System` messages (e.g. "Dr. Ahmed joined the call") are created server-side only, never via a client-supplied `messageType` |
| Appointment state | Must be `Confirmed` or `InProgress` — matches the same window chat is meaningful in, consistent with `JoinCall`'s state check |
| Sender | Must be a participant of `appointmentId` (Requirements §3.4 — chat authorization rule) |

`content` is encrypted at rest once past validation (Requirements §3.4 / §5) — validation happens on the plaintext before encryption, not after.

---

## 6. What's deliberately not in this contract

Consistent with the same "don't add what v1 doesn't need" principle used throughout this series (Architecture Document, Section 15):

- No *general-purpose* Admin endpoints beyond the v1.5 minimal scope (payout ledger review/settlement, consultant verification — see the Admin section above) — full analytics/reporting/user-management stays deferred to v2 (README §3.3.2, Architecture Document §15).
- No public access to `/internal/*` and no direct client access to any service or to the broker — everything goes through the Gateway (Section 1.5). (FCM device registration *is* in v1: `POST/DELETE /notifications/device-token`, Communication service.)
- No file/attachment upload endpoints — Storage is explicitly deferred (Requirements §3.5 / Architecture §19).
- No `PATCH` partial-update semantics — `PUT` replaces the full resource everywhere in v1, which is simpler to reason about and sufficient at this scale.

---

## 7. Internal APIs (service-to-service, not exposed by the Gateway)

These routes exist only on the internal network. They are used where the caller needs the answer immediately; everything else is an event (README §1.1, Architecture §4.5).

**Authentication.** Each service holds its own client credentials. Identity issues **short-lived service tokens** (client-credentials flow) whose audience is the target service and whose scope names the permission (for example `chat:read`). A service rejects any token whose audience or scope does not match, even though the network is already private.

**Resilience policy for every synchronous call:** a short timeout (a few seconds), retries with jitter **only for idempotent calls**, and a circuit breaker. The caller maps a failure to a clear public error (`503` or `502`), never to a partial state.

| Endpoint (service) | Request | Response | Notes |
|---|---|---|---|
| `POST /internal/payments` (**Payments**) | `{ appointmentId, patientUserId, consultantUserId, consultantCountry, idempotencyKey }` | `{ paymentId, provider, amount, currency, clientSecret }` | **Create-or-get**, idempotent on `idempotencyKey`. Resolves the provider from the country, applies the consultation price, re-retrieves the `clientSecret` for an existing `PaymentIntent`. `409` if the consultant's payment account is not ready, `502` on provider failure. |
| `POST /internal/appointments/{appointmentId}/join` (**Scheduling**) | `{ userId }` | `{ state: "waiting" \| "ready" \| "started", otherParticipantUserId }` | Authorizes the participant and status, records the arrival (earliest wins), checks the consultant is not `InProgress` elsewhere, and starts the call when both have arrived. `403` not a participant, `409` wrong status or `NoShow`. |
| `GET /internal/appointments/{appointmentId}/messages` (**Communication**) | scope `chat:read` | ordered, decrypted messages | Used by the AI worker to build the summary context. Only the AI service's token carries this scope. |
| `GET /internal/consultants/snapshot?updatedAfter=` (**Profiles**) | — | consultant snapshot rows | Rebuilds `Scheduling.ConsultantSnapshot` (deployment, recovery). |
| `GET /internal/appointments/access?updatedAfter=` (**Scheduling**) | — | participants + status rows | Rebuilds `Communication.AppointmentAccess`. |
| `GET /internal/payment-accounts/readiness?updatedAfter=` (**Payments**) | — | readiness rows | Rebuilds the `PaymentAccountReady` part of the consultant snapshot. |

**Event envelope** (every message on the broker):

```json
{
  "messageId": "2f1c...",
  "type": "PaymentSucceeded",
  "version": 1,
  "occurredAt": "2026-11-17T10:15:00Z",
  "correlationId": "7b3d...",
  "payload": { "paymentId": "...", "appointmentId": "..." }
}
```

`messageId` is what every consumer's inbox deduplicates on. Changes to a payload are **additive only**; a breaking change publishes a new `type`/`version` alongside the old one until all consumers have moved. The event catalogue itself lives in README §1.1.

---

**This closes the System Design series.** All five documents — README, ERD, Architecture, Sequence Diagrams, API Contract (plus the Security Deep-Dive, still to be updated for the service split) — describe the microservices design.
