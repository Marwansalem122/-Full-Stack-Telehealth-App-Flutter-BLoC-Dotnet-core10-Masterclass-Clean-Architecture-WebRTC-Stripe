# AI Telehealth Platform — Security & Authentication Deep-Dive

**System Design Series · Document 5 of 5** (ERD → Architecture → Sequence Diagrams → API Contract → **Security Deep-Dive**)
**Stack:** ASP.NET Core 10 services (Clean Architecture, CQRS/MediatR) behind a YARP gateway + RabbitMQ + Flutter (Clean Architecture, BLoC)
**Status:** v2 — 🔁 محدَّث لمعمارية الـ Microservices (README §1.1): نظام الـ auth بالكامل داخل خدمة **Identity**، الـ rate limiting الأول في الـ **Gateway**، التوقيع بـ RS256 + JWKS بدل HS256، وقسم جديد (§8.6) للأمان بين الخدمات. السابق (v1) — closes the authentication/security gaps identified post-API-Contract: Forgot/Reset Password, Email Verification, Change Password, Password Policy, Refresh Token Security, Account Lockout/Brute-force Protection

---

## 1. ما هي هذه الوثيقة؟

بعد الانتهاء من System Design الأساسي (ERD, Architecture, Sequence Diagrams, API Contract)، تبين أن هناك 6 مواضيع أمنية حرجة لم تُغطّى بالتفصيل الكافي لـ Production-Ready System. هذه الوثيقة تغلق هذه الثغرات — كل قرار هنا مبني على القرارات السابقة (مثلاً: نفس نمط `TokenHash` المستخدم في `RefreshTokens` يُعاد استخدامه في `PasswordResetTokens`).

المواضيع المغطاة:
1. **Forgot Password / Reset Password Flow** — مع حماية كاملة ضد enumeration attacks
2. **Email Verification** — إلزامي قبل السماح بأي إجراء حجز/دفع
3. **Change Password** — مع إبطال جميع الجلسات النشطة (security-first approach)
4. **Password Policy** — قواعد قوية + NIST guidelines
5. **Refresh Token Security** — تفاصيل التدوير (Rotation) + اكتشاف السرقة (Detection) + Family Binding
6. **Account Lockout / Brute-force Protection** — rate limiting على مستوى endpoint + account-level lockout

---

## 2. Forgot Password / Reset Password

### 2.1 الفلسفة: "Same Response, Different Paths"

أخطر خطأ في تصميم Forgot Password هو **User Enumeration**: إذا كان الرد يختلف بين "هذا الإيميل موجود" و"هذا الإيميل غير موجود"، فالمهاجم يستطيع بناء قائمة بجميع مستخدمي المنصة. القاعدة الذهبية:

> **بغض النظر عن وجود الإيميل في قاعدة البيانات، الرد للمستخدم يجب أن يكون متطابقًا تمامًا.**

### 2.2 ERD — الجدول الجديد

```mermaid
erDiagram
    USERS ||--o{ PASSWORD_RESET_TOKENS : "requests"

    PASSWORD_RESET_TOKENS {
        guid Id PK
        guid UserId FK
        string TokenHash
        datetime ExpiresAt
        datetime CreatedAt
        datetime UsedAt
        string RequestIpAddress
        string UserAgent
        bool IsUsed
    }
```

> **⚠️ لماذا `TokenHash` وليس `Token`؟** نفس المبدأ المستخدم في `RefreshTokens`: إذا تسربت قاعدة البيانات، لا يمكن للمهاجم استخدام الـ hash مباشرة. الـ raw token يبقى فقط في البريد الإلكتروني للمستخدم.

### 2.3 Sequence Diagram — Forgot Password

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as ASP.NET Core API
    participant DB as SQL Server
    participant MQ as Email Service (SendGrid/AWS SES)

    F->>API: POST /auth/forgot-password { email }
    API->>DB: SELECT User WHERE Email = ?
    alt User exists
        API->>DB: DELETE old unused tokens for this user
        API->>API: Generate crypto-random token (256-bit)
        API->>API: Hash token (SHA256)
        API->>DB: INSERT PasswordResetToken (TokenHash, ExpiresAt = Now+1h)
        API->>MQ: Send reset email (raw token in URL)
        Note right of API: URL: /reset-password?token=RAW_TOKEN&email=user@example.com
    else User does NOT exist
        Note right of API: Do NOTHING — no DB write, no email
    end
    API-->>F: 200 OK { "message": "If this email exists, a reset link has been sent." }
    Note right of F: نفس الرد تمامًا في الحالتين — لا يوجد طريقة للتمييز
```

### 2.4 Sequence Diagram — Reset Password

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as ASP.NET Core API
    participant DB as SQL Server

    F->>API: POST /auth/reset-password { token, email, newPassword }
    API->>API: Hash incoming token (SHA256)
    API->>DB: SELECT token WHERE TokenHash = ? AND User.Email = ?
    alt Token not found OR expired OR already used
        API-->>F: 400 Bad Request { "title": "Invalid or expired token" }
    else Token valid
        API->>DB: BEGIN TRANSACTION
        API->>DB: UPDATE User.PasswordHash (ASP.NET Core Identity)
        API->>DB: UPDATE PasswordResetToken SET IsUsed = true, UsedAt = Now
        API->>DB: DELETE ALL RefreshTokens for this user (force re-login everywhere)
        API->>DB: COMMIT
        API-->>F: 200 OK { "message": "Password reset successful. Please log in." }
    end
```

### 2.5 API Contract

#### `POST /auth/forgot-password`
```json
// Request
{ "email": "user@example.com" }

// Response 200 (دائمًا — حتى لو الإيميل غير موجود)
{
  "message": "If this email is registered, you will receive a password reset link shortly."
}
```

**قواعد السلوك:**
- الرد يستغرق **نفس الوقت تقريبًا** في الحالتين (لمنع timing attacks). يمكن تحقيق ذلك بـ `Task.Delay(random 50-150ms)` في مسار "User not found".
- لا يتم إنشاء token إلا إذا كان المستخدم موجودًا وموثق الإيميل (`EmailConfirmed = true`). إذا لم يكن موثقًا، نعيد نفس الرد 200 ولكن لا نرسل بريد — هذا يمنع إرسال بريد عشوائي (email bombing) لإيميلات غير مسجلة.
- Token صلاحيته **1 ساعة** فقط.
- Token يُستخدم **مرة واحدة فقط** (`IsUsed` flag).

#### `POST /auth/reset-password`
```json
// Request
{
  "email": "user@example.com",
  "token": "raw-token-from-email",
  "newPassword": "NewSecurePass123!"
}

// Response 200
{ "message": "Password updated successfully." }

// Response 400
{
  "type": ".../errors/invalid-token",
  "title": "Invalid or Expired Token",
  "status": 400,
  "detail": "The reset token is invalid, expired, or already used."
}
```

### 2.6 قرارات مقفلة

| القرار | التوضيح |
|---|---|
| **Token length** | 256-bit cryptographically random (32 bytes hex = 64 chars) |
| **Token storage** | SHA256 hash only — raw token never persisted |
| **Token expiry** | 1 hour absolute |
| **Single-use** | `IsUsed` flag — used token = invalid forever |
| **Post-reset action** | جميع `RefreshTokens` للمستخدم تُحذف — يُجبر على إعادة تسجيل الدخول على جميع الأجهزة |
| **Rate limit** | 3 طلبات/ساعة/IP على `/auth/forgot-password` |

---

## 3. Email Verification

### 3.1 الفلسفة: "Verify Before Trust"

في v1، لا يمكن للمستخدم حجز موعد أو إكمال أي إجراء مالي حتى يُوثق إيميله. هذا ليس "nice to have" — بل حماية ضد:
- تسجيلات وهمية (fake accounts)
- إرسال إشعارات عشوائية (email bombing)
- عدم القدرة على استعادة كلمة المرور (لأن Forgot Password يرفض إرسال بريد لإيميل غير موثق)

### 3.2 ERD — تعديل على `Users`

```mermaid
erDiagram
    USERS {
        guid Id PK
        string Name
        string Email UK
        string PasswordHash
        string Role
        bool EmailConfirmed
        string EmailVerificationTokenHash
        datetime EmailVerificationSentAt
        datetime CreatedAt
    }
```

> **⚠️ لماذا لا نستخدم جدول منفصل للـ verification tokens؟** لأنها token مؤقتة جدًا (24 ساعة) ولا تحتاج history — كل تسجيل جديد يُلغي القديم. لكن إذا أردنا audit trail في v2، ننقلها لجدول `EmailVerificationTokens` منفصل.

### 3.3 Sequence Diagram — Registration مع Email Verification

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as ASP.NET Core API
    participant DB as SQL Server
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
    Note right of F: Flutter يُظهر شاشة "يرجى تفعيل إيميلك"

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

### 3.4 API Contract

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

// Response 200 (نفس الرد دائمًا — anti-enumeration)
{ "message": "If this email is registered and unverified, a new link has been sent." }
```

**Rate limit:** 3 طلبات/ساعة على `/auth/resend-verification`.

### 3.5 Guard Clauses — أين يُمنع المستخدم غير الموثق؟

| العملية | النقطة التي يُمنع فيها |
|---|---|
| **حجز موعد** | `POST /appointments` (خدمة **Scheduling**) — يقرأ الـ claim `emailConfirmed` من الـ JWT ويُرجع `403 Forbidden` مع `detail: "Email verification required"`. 🔁 الـ claim يتحدّث عند تجديد الـ access token فقط، لذلك بعد تأكيد البريد على الـ client استدعاء `POST /auth/refresh` (أو تسجيل الدخول مجددًا) ليحصل على claim محدَّث |
| **الدفع** | ممنوع ضمنيًا لأن الحجز ممنوع |
| **Forgot Password** | لا يُرسل بريد لإيميل غير موثق — لكن الرد 200 متطابق |
| **Chat/Video** | 🔁 `JoinCall` يُقرَّر في **Scheduling** (المشارك + الحالة `Confirmed`/`InProgress`)، والـ chat يعتمد على الـ replica المحلي `AppointmentAccess` في **Communication**؛ موعد لم يُدفع ثمنه لا يصل لحالة `Confirmed` أصلًا |

---

## 4. Change Password

### 4.1 الفلسفة: "Active Sessions Are a Liability"

عندما يغير المستخدم كلمة المرور، يجب أن نفترض أن السبب قد يكون اكتشاف اختراق. لذلك:
> **تغيير كلمة المرور = إبطال جميع الجلسات النشطة (جميع Refresh Tokens) + إجبار إعادة تسجيل الدخول.**

### 4.2 Sequence Diagram

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as ASP.NET Core API
    participant DB as SQL Server

    F->>API: POST /auth/change-password (Bearer token)
    API->>API: Authenticate JWT
    API->>API: Authorize (any authenticated user)
    API->>DB: SELECT User (including PasswordHash)
    API->>API: Verify currentPassword against stored hash (ASP.NET Identity)
    alt Current password incorrect
        API-->>F: 400 Bad Request { "errors": { "currentPassword": ["Incorrect password"] } }
    else Current password correct
        API->>API: Validate newPassword against policy
        API->>DB: BEGIN TRANSACTION
        API->>DB: UPDATE User.PasswordHash = newPassword (hashed)
        API->>DB: DELETE ALL RefreshTokens WHERE UserId = currentUser
        API->>DB: COMMIT
        API-->>F: 200 OK { "message": "Password changed. Please log in again." }
        Note right of F: Flutter يُلغي جميع التوكنات المحلية ويذهب لشاشة Login
    end
```

### 4.3 API Contract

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

**هام:** لا يوجد `refreshToken` في الـ request — نحن نستخدم الـ `accessToken` (JWT) للمصادقة. لكننا نحذف **جميع** refresh tokens للمستخدم (بما في ذلك الذي يُستخدم حاليًا) لأننا لا نعرف أي جهاز قد يكون مخترقًا.

---

## 5. Password Policy

### 5.1 القواعد (مبنية على NIST SP 800-63B)

| القاعدة | القيمة | التبرير |
|---|---|---|
| **Minimum length** | 12 characters | NIST 2024: length > complexity |
| **Maximum length** | 128 characters | منع DoS على hashing algorithm |
| **Character variety** | At least 3 of 4: uppercase, lowercase, digit, special | لا نتطلب الكل — يكفي 3 أنواع |
| **Common password check** | Reject top 10,000 known passwords (HaveIBeenPwned list) | prevents credential stuffing |
| **No personal info** | Reject passwords containing email prefix or name | custom rule |
| **History** | **v1: NOT enforced** | يتطلب جدول `PasswordHistory` — v2 |
| **Expiry** | **v1: NOT enforced** | NIST 2024: forced expiry is harmful |

### 5.2 Implementation

```csharp
// FluentValidation rule example
RuleFor(x => x.Password)
    .MinimumLength(12).WithMessage("Password must be at least 12 characters.")
    .MaximumLength(128).WithMessage("Password cannot exceed 128 characters.")
    .Must(HaveAtLeastThreeCharacterTypes).WithMessage("Password must contain at least 3 of: uppercase, lowercase, number, special character.")
    .Must(NotBeCommonPassword).WithMessage("This password is too common. Please choose a stronger one.")
    .Must(NotContainPersonalInfo).WithMessage("Password cannot contain your name or email.");
```

**Common password list:** ملف JSON يحتوي top 10,000 passwords من [SecLists](https://github.com/danielmiessler/SecLists) — يُحمل في الذاكرة عند startup (حجمه ~100KB).

### 5.3 API Contract — Policy Endpoint

#### `GET /auth/password-policy`
```json
// Response 200 (public endpoint — no auth needed)
{
  "minLength": 12,
  "maxLength": 128,
  "requiredCharacterTypes": 3,
  "allowedSpecialCharacters": "!@#$%^&*()_+-=[]{}|;:,.<>?"
}
```

Flutter يستدعي هذا endpoint عند شاشة التسجيل/تغيير كلمة المرور ليُظهر المتطلبات للمستخدم قبل البدء.

---

## 6. Refresh Token Security — Deep Dive

### 6.1 الفلسفة: "Detect Theft, Don't Just Prevent It"

الـ Refresh Token هو أقوى credential في النظام — إذا سرق، يمكن استخدامه للحصول على access tokens جديدة إلى الأبد (حتى expiry). الحماية لا تقتصر على "تخزينه بأمان" بل تشمل:

1. **Token Rotation** — كل استخدام لـ refresh token يُنتج token جديد ويُلغي القديم
2. **Reuse Detection** — إذا استُخدم token مُلغى، هذا يعني سرقة
3. **Family Binding** — جميع tokens الناتجة من نفس تسجيل الدخول الأول تنتمي لـ "family" واحدة
4. **Binding** — ربط التوكن بـ fingerprint خفيف (IP + UserAgent hash — v1 minimal)

### 6.2 ERD — تعديل على `RefreshTokens`

```mermaid
erDiagram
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
```

**الحقول الجديدة:**
- `FamilyId`: GUID يُنشأ عند تسجيل الدخول الأول — جميع tokens الناتجة من rotation تشترك فيه
- `ReplacedByTokenId`: يشير للـ token الجديد الذي استبدل هذا — مفيد لـ audit trail
- `RevocationReason`: enum (`ReplacedByRotation`, `PasswordChanged`, `UserLogout`, `ReuseDetected`, `AdminAction`)

### 6.3 Sequence Diagram — Normal Rotation

```mermaid
sequenceDiagram
    participant F as Flutter
    participant API as ASP.NET Core API
    participant DB as SQL Server

    F->>API: POST /auth/refresh { refreshToken }
    API->>API: Hash incoming token (SHA256)
    API->>DB: SELECT token WHERE TokenHash = ? AND RevokedAt IS NULL AND ExpiresAt > Now
    alt Token not found OR expired OR revoked
        API-->>F: 401 Unauthorized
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

### 6.4 Sequence Diagram — Reuse Detection (Theft Scenario)

```mermaid
sequenceDiagram
    participant Attacker as Attacker (stole old token)
    participant Legit as Legitimate User
    participant API as ASP.NET Core API
    participant DB as SQL Server

    Note over Attacker,Legit: السارق يحاول استخدام token قديم تم تدويره
    Attacker->>API: POST /auth/refresh { stolenOldToken }
    API->>API: Hash token
    API->>DB: SELECT token
    API->>DB: Token found BUT RevokedAt IS NOT NULL (already rotated!)
    API->>DB: BEGIN TRANSACTION
    API->>DB: UPDATE token SET RevocationReason = ReuseDetected
    API->>DB: DELETE ALL RefreshTokens in this FamilyId (nuclear option)
    API->>DB: COMMIT
    API-->>Attacker: 401 Unauthorized (generic message — لا نُفيده بشيء)

    Note over Legit: المستخدم الشرعي يحاول استخدام آخر token صالح
    Legit->>API: POST /auth/refresh { hisValidToken }
    API->>DB: Token found BUT Family was wiped (ReuseDetected)
    API-->>Legit: 401 Unauthorized
    Note right of Legit: المستخدم يُجبر على إعادة تسجيل الدخول — السارق مُمنع أيضًا
```

### 6.5 API Contract — تعديلات

#### `POST /auth/refresh` (مُحدّث)
```json
// Request
{ "refreshToken": "raw-token" }

// Response 200 (normal)
{
  "accessToken": "eyJ...",
  "refreshToken": "new-raw-token...",
  "expiresIn": 3600
}

// Response 401 (any failure — generic, no enumeration)
{
  "type": ".../errors/authentication-failed",
  "title": "Authentication Failed",
  "status": 401,
  "detail": "Invalid or expired session. Please log in again."
}
```

**هام:** سواء كان الفشل بسبب expiry، أو revocation، أو reuse detection — الرد دائمًا 401 بنفس الشكل. لا نُعطي المهاجم أي معلومة.

### 6.6 قرارات مقفلة

| القرار | التوضيح |
|---|---|
| **Token lifetime** | Refresh token: 7 days. Access token (JWT): 15 minutes. |
| **Rotation** | إجباري — كل refresh يُنتج token جديد |
| **Reuse detection** | إذا استُخدم token مُلغى → حذف **جميع** tokens في نفس الـ family |
| **Storage** | SHA256 hash فقط — raw token في Flutter Secure Storage |
| **Expiry cleanup** | Hosted BackgroundService يحذف tokens منتهية الصلاحية (>30 يوم) |

---

## 7. Account Lockout / Brute-force Protection

### 7.1 الطبقات — Defense in Depth

لا نعتمد على آلية واحدة — بل 3 طبقات:

```
┌─────────────────────────────────────┐
│  Layer 1: Endpoint Rate Limiting    │  ← Gateway (YARP + .NET Rate Limiter), per IP
│  (يحمي جميع endpoints)              │
├─────────────────────────────────────┤
│  Layer 2: Account Lockout           │  ← خدمة Identity (ASP.NET Core Identity)
│  (يحمي حسابات المستخدمين)           │
├─────────────────────────────────────┤
│  Layer 3: Progressive Delays        │  ← Middleware داخل خدمة Identity
│  (يُبطئ المهاجم دون lockout كامل)  │
└─────────────────────────────────────┘
```

### 7.2 Layer 1: Endpoint Rate Limiting (.NET Built-in)

> 🔁 تُنفَّذ هذه الطبقة في **الـ Gateway** (يمكن لـ Identity تكرارها على endpoints الـ auth كحماية إضافية). تنبيهان: (1) يجب ضبط الـ trusted proxy / `X-Forwarded-For` وإلا سيُقاس IP الـ load balancer بدل IP المستخدم. (2) لو شُغِّل الـ Gateway بأكثر من instance تصبح حالة الـ limiter خاصة بكل instance ما لم تُخزَّن في Redis.

```csharp
// Program.cs — Fixed Window Limiter
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("auth", opt =>
    {
        opt.PermitLimit = 10;
        opt.Window = TimeSpan.FromMinutes(1);
        opt.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        opt.QueueLimit = 0; // no queue — hard reject
    });

    options.AddFixedWindowLimiter("ai", opt =>
    {
        opt.PermitLimit = 10;
        opt.Window = TimeSpan.FromMinutes(1);
    });

    options.OnRejected = async (context, token) =>
    {
        context.HttpContext.Response.StatusCode = 429;
        await context.HttpContext.Response.WriteAsJsonAsync(new
        {
            type = ".../errors/rate-limit-exceeded",
            title = "Too Many Requests",
            status = 429,
            detail = "Please slow down and try again later.",
            retryAfter = context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter) ? retryAfter.TotalSeconds : 60
        });
    };
});
```

**الـ policies:**

| Endpoint Group | Policy | Limit | Window |
|---|---|---|---|
| `/auth/*` (except register) | `auth` | 10 | 1 minute |
| `/auth/register` | `auth_strict` | 3 | 1 minute |
| `/auth/forgot-password` | `auth_strict` | 3 | 1 hour |
| `/ai/symptom-check` | `ai` | 10 | 1 minute |
| `/appointments` | `standard` | 30 | 1 minute |
| All other endpoints | `standard` | 60 | 1 minute |

### 7.3 Layer 2: Account Lockout (ASP.NET Core Identity)

```csharp
// Identity configuration
builder.Services.Configure<IdentityOptions>(options =>
{
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.AllowedForNewUsers = true;
});
```

**السلوك:**
- 5 محاولات تسجيل دخول فاشلة متتالية → الحساب مُقفل لـ 15 دقيقة
- الرد يبقى **generic** — `401 Unauthorized` بنفس الشكل سواء كان الباسورد خطأ أم الحساب مقفل. لا نُفيد المهاجم بأن الحساب موجود.
- **هام:** يجب تفعيل `AllowedForNewUsers = true` — افتراضيًا ASP.NET Identity يُعطل الـ lockout للمستخدمين الجدد (!).

### 7.4 Layer 3: Progressive Delays (Custom Middleware)

```csharp
// Middleware يُضاف بعد Rate Limiter
// لكل IP: عدد المحاولات الفاشلة في آخر 5 دقائق
// إذا > 3 → Response delay = (attempts - 3) * 2 seconds (max 10s)
```

هذا يُبطئ brute-force attacks دون التأثير على المستخدم العادي. يُخزن في Redis في v2، لكن في v1 يُخزن في-memory (كافٍ لـ single instance من خدمة **Identity** — 🔁 تشغيل أكثر من instance منها يتطلب Redis، وإلا تُحسب المحاولات الفاشلة لكل instance على حدة).

### 7.5 ERD — جدول `FailedLoginAttempts` (للـ audit trail)

```mermaid
erDiagram
    FAILED_LOGIN_ATTEMPTS {
        guid Id PK
        string EmailAttempted
        string IpAddress
        string UserAgent
        datetime AttemptedAt
        bool WasSuccessful
    }
```

> **هذا الجدول للـ audit فقط — لا يُستخدم في منطق الـ lockout.** الـ lockout يعتمد على ASP.NET Identity built-in. لكن تسجيل المحاولات يساعد في:
> - اكتشاف هجمات موزعة (distributed brute-force)
> - تحليل أنماط الهجمات
> - v2: alerting rules (">100 failed attempts from different IPs in 1 hour")

### 7.6 API Contract — Rate Limit Response

#### `429 Too Many Requests`
```json
{
  "type": ".../errors/rate-limit-exceeded",
  "title": "Too Many Requests",
  "status": 429,
  "detail": "You have made too many requests. Please try again later.",
  "retryAfter": 45
}
```

**Headers:**
```
Retry-After: 45
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 0
```

---

## 8. ملخص التعديلات على الوثائق السابقة

### 8.1 ERD — الجداول الجديدة/المُعدلة

| الجدول | التعديل |
|---|---|
| `Users` | إضافة: `EmailConfirmed`, `EmailVerificationTokenHash`, `EmailVerificationSentAt` |
| `RefreshTokens` | إضافة: `FamilyId`, `ReplacedByTokenId`, `RevocationReason`, `RequestIpAddress`, `UserAgent` |
| `PasswordResetTokens` | جديد — نسخة مُبسطة من `RefreshTokens` pattern |
| `FailedLoginAttempts` | جديد — audit trail فقط |

### 8.2 API Contract — Endpoints الجديدة

| Method | Route | Auth | Purpose |
|---|---|---|---|
| POST | `/auth/forgot-password` | — | Request password reset link |
| POST | `/auth/reset-password` | — | Reset password using token |
| POST | `/auth/verify-email` | — | Verify email address |
| POST | `/auth/resend-verification` | — | Resend verification email |
| POST | `/auth/change-password` | ✓ | Change password (invalidates all sessions) |
| GET | `/auth/password-policy` | — | Get password requirements |

### 8.3 Sequence Diagrams — الجديدة

1. **Forgot Password** — مع anti-enumeration
2. **Reset Password** — مع حذف جميع الجلسات
3. **Email Verification** — during registration
4. **Refresh Token Rotation** — normal flow
5. **Refresh Token Reuse Detection** — theft scenario

### 8.4 قرارات أمنية مقفلة

| # | القرار | المستند |
|---|---|---|
| 1 | **Anti-enumeration** — ردود `/auth/forgot-password` و `/auth/login` متطابقة تمامًا | §2.1, §7.3 |
| 2 | **Token hashing** — كل tokens (refresh, reset, verification) تُخزن كـ SHA256 hash فقط | §2.2, §6.2 |
| 3 | **Post-password-change session kill** — تغيير كلمة المرور يحذف جميع refresh tokens | §4.2 |
| 4 | **Reuse detection = nuclear option** — استخدام token مُلغى يُلغي **جميع** tokens في نفس الـ family | §6.4 |
| 5 | **Email verification gate** — لا حجز/دفع بدون `EmailConfirmed = true` (🔁 يُفرض عبر claim في الـ JWT داخل Scheduling) | §3.5 |
| 6 | **Rate limiting layered** — 3 طبقات: endpoint limiter + account lockout + progressive delays | §7.1 |
| 7 | **Password policy NIST-based** — 12 chars min, no forced expiry, common password rejection | §5.1 |
| 8 | **Single-service atomicity** — أي عملية تتضمن multiple writes داخل خدمة واحدة (مثل change password + delete tokens في Identity) تكون في transaction واحدة. 🔁 لا يوجد transaction يمتد على أكثر من خدمة (Outbox/Inbox بدلًا منه، README §1.1) | §4.2 |
| 9 | **RS256 + JWKS** — Identity وحدها تملك المفتاح الخاص؛ باقي الخدمات تتحقق offline؛ لا shared secret | §8.6 |
| 10 | **Service-to-service auth** — service tokens (audience + scope)، و`/internal/*` لا تمر عبر الـ Gateway | §8.6 |
| 11 | **لا raw tokens ولا بيانات صحية في الـ events** — الـ outbox والـ broker لا يحملان إلا الحد الأدنى من الـ IDs والحقول | §8.6 |
| 12 | **Secrets لكل خدمة** — مفتاح توقيع الـ webhook في Payments فقط، ومفتاح تشفير الشات في Communication فقط، ومفتاح الـ LLM في AI فقط | §8.6 |

---

## 8.5. FCM Device Token Security

FCM device tokens (`UserDeviceTokens`) are **not authentication credentials** — they are delivery addresses. However, they require basic protection:

- **Token storage:** Stored in plaintext (not hashed). Unlike refresh tokens or reset tokens, FCM tokens are not secrets — they are identifiers that FCM itself issues and can invalidate. Hashing them would prevent the backend from sending pushes.
- **Scope:** A token is only valid for push notifications to that specific device. It cannot be used to authenticate as the user or access their data.
- **Revocation:** On logout, the token is deleted from `UserDeviceTokens`. If a token is compromised (e.g., device stolen), the user can log out from any other device to invalidate it.
- **Rotation:** FCM tokens rotate automatically (app reinstall, token refresh). The backend handles replacement via `POST /notifications/device-token`.
- **No sensitive data in FCM payload:** The FCM message contains only `type`, `appointmentId`, and a display title/body. No PHI (Protected Health Information) is sent via FCM. If the user taps the notification, the app fetches full details via authenticated API call.

## 8.6. الأمان في معمارية الـ Microservices (🔁 جديد)

**JWT: RS256 + JWKS بدل HS256.** كانت الـ shared secret تعمل لخدمة واحدة. مع ست خدمات كان لازم نوزّع الـ secret على كل واحدة، وأي خدمة تُخترق تستطيع توقيع token لأي مستخدم. الآن:
- **Identity وحدها** تملك المفتاح الخاص وتوقّع الـ access tokens (header يحمل `kid`).
- تنشر **JWKS endpoint** بالمفاتيح العامة؛ الـ Gateway وكل خدمة يتحققون **offline** (من غير استدعاء Identity في كل request).
- **Key rotation:** نشر المفتاح الجديد بجانب القديم لمدة صلاحية access token واحدة ثم سحب القديم.
- الـ claims كما هي: `sub`, `role`, `emailConfirmed`.
- **حدود معروفة:** التحقق offline يعني أن الـ access token **لا يمكن إلغاؤه قبل انتهائه**. تغيير كلمة المرور أو logout يلغي الـ refresh tokens فقط (§4.2, §6)، وهو نفس سلوك v1 لكنه الآن ينطبق على كل الخدمات. الحل هو صلاحية قصيرة للـ access token، لا قائمة إلغاء مركزية في v1.

**الـ Gateway ليس خط الدفاع الوحيد.** كل خدمة تتحقق من الـ JWT بنفسها وتطبّق **resource ownership** (هل هذا الـ appointment يخص هذا المستخدم؟). الـ Gateway يعمل routing وrate limiting وتحققًا مبدئيًا، لكن خدمة تُستدعى من داخل الشبكة لا تثق بأن الـ Gateway فعل ذلك.

**Service-to-service:**
- مسارات `/internal/*` **لا يعرضها الـ Gateway أبدًا**، وتعمل داخل شبكة Docker الداخلية فقط.
- كل خدمة لها client credentials؛ Identity تُصدر **service tokens** قصيرة الصلاحية بـ `aud` = الخدمة الهدف و`scope` = الصلاحية المحددة (مثل `chat:read`). الخدمة ترفض أي token لا يطابق الـ audience أو الـ scope.
- عزل الشبكة طبقة إضافية وليست بديلًا عن الـ token.

**الـ Replicas ليست authorization.** `ConsultantSnapshot` و`AppointmentAccess` تُستخدم للتصفية السريعة (gating) فقط، وقد تكون متأخرة لحظيًا. القرار النهائي دائمًا للخدمة المالكة للبيانات.

**ما لا يجب أن يمر عبر الـ events:** لا raw tokens (verification / reset / refresh) — لهذا تبقى رسائل الـ auth الإلكترونية داخل Identity ولا تمر عبر الـ broker. لا محتوى رسائل الشات ولا بيانات صحية. الـ event يحمل IDs والحد الأدنى من الحقول. جدول الـ outbox نفسه يستحق نفس حماية قاعدة بياناته.

**الأسرار لكل خدمة، لا أسرار مشتركة:**
| السر | يُحفظ في |
|---|---|
| مفتاح توقيع الـ JWT الخاص | Identity |
| signing secret لـ Stripe / البوابة الإقليمية | Payments |
| مفتاح تشفير `ChatMessage.Content` | Communication |
| مفتاح الـ LLM | AI |
| credentials قاعدة البيانات (login منفصل لكل خدمة) | كل خدمة لقاعدة بياناتها فقط |

**الـ Webhooks:** التحقق من التوقيع يتم في **Payments** (تملك الـ signing secret)، والـ Gateway يمرر الـ body **كما هو بدون أي تعديل** لأن أي تغيير في الـ raw body يُبطل التوقيع.

**بيانات الـ AI:** يستقبل الـ AI worker نص المحادثة مفكوك التشفير عبر `chat:read` طوال مدة المهمة فقط ولا يخزّن الرسائل الخام، إنما الملخص الناتج. جدول `AISummaries` يحتوي بيانات طبية، فهو من أعلى الجداول حساسية: الوصول لقاعدة `ai` مقصور على خدمة AI، والتشفير at-rest (TDE كحد أدنى) **بند مفتوح لم يُقرَّر بعد**.

## 9. Out of Scope (v1) — Security

- **2FA/MFA** — v2 (TOTP/SMS)
- **OAuth/Social Login** — v2 (Google, Apple Sign-In)
- **Device fingerprinting advanced** — v2 (geolocation, hardware ID)
- **Password history** — v2 (يتطلب جدول `PasswordHistory`)
- **IP allowlisting** — v2
- **Session management UI** — v2 ("Log out all other devices")
- **Security audit log** — v2 (جدول `SecurityEvents` مفصل)
- **CAPTCHA** — v2 (reCAPTCHA v3 على `/auth/register` و `/auth/forgot-password`)
- **mTLS / service mesh بين الخدمات** — v2 (v1: service tokens + عزل الشبكة)
- **Secrets manager (Key Vault / Vault)** — v2 (v1: environment variables / Docker secrets لكل خدمة)
- **قائمة إلغاء مركزية للـ access tokens** — v2 (v1: صلاحية قصيرة)

---

**هذا يُغلق الثغرات الأمنية المُحددة.** جميع الوثائق الخمسة محدَّثة لمعمارية الـ Microservices (README §1.1). بند واحد يبقى مفتوحًا عمدًا: تشفير قاعدة بيانات AI at-rest (§8.6).
