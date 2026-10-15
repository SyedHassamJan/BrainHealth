# BrainHealth — Full System Documentation

> **Purpose:** This document is a complete technical reference for the BrainHealth FYP. It is written to be fed to an AI (or read by a new engineer) to give full understanding of the system: stack, architecture, data model, RBAC, authentication flow, API surface, and design patterns used.

> **Build status:** this document describes the NestJS API, the Next.js web app, the questionnaire module (§5.4), the screening/fusion module and the ML service (§5.7). A React Native mobile app now exists in `brainhealth-mobile/` (Phase 1: **patient-only** app; see its README). It consumes the API unchanged; the mobile-specific backend changes from `IMPLEMENTATION_BRIEF.md` (`expoPushToken` + `POST /user/push-token`, OAuth `redirect_uri`/code exchange) are **not implemented yet**.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [High-Level Architecture](#3-high-level-architecture)
4. [Database / Data Model](#4-database--data-model)
5. [Backend — NestJS](#5-backend--nestjs)
   - 5.1 [Module Map](#51-module-map)
   - 5.2 [Authentication System](#52-authentication-system)
   - 5.3 [RBAC — Role-Based Access Control](#53-rbac--role-based-access-control)
   - 5.4 [Feature Modules & APIs](#54-feature-modules--apis)
   - 5.5 [Cross-Cutting Concerns](#55-cross-cutting-concerns)
   - 5.6 [External Integrations](#56-external-integrations)
6. [Frontend — Next.js](#6-frontend--nextjs)
   - 6.1 [Project Structure](#61-project-structure)
   - 6.2 [State Management](#62-state-management)
   - 6.3 [Data Fetching Pattern](#63-data-fetching-pattern)
   - 6.4 [Authentication Flow (Frontend)](#64-authentication-flow-frontend)
   - 6.5 [Route Protection (AuthGuard)](#65-route-protection-authguard)
   - 6.6 [Axios API Client & Token Refresh](#66-axios-api-client--token-refresh)
7. [Full API Reference](#7-full-api-reference)
8. [Software Design Patterns Used](#8-software-design-patterns-used)
9. [End-to-End Request Flows](#9-end-to-end-request-flows)
10. [Environment Variables](#10-environment-variables)
11. [Running the Project](#11-running-the-project)

---

## 1. Project Overview

**BrainHealth** is an AI-powered mental health support platform designed specifically for Pakistani students and young adults. It is a Final Year Project (FYP).

**Core capabilities:**

| Feature | Description |
|---|---|
| 🔐 Auth | Email/password + Google OAuth with JWT access + refresh tokens |
| 📓 Journaling | Private journal entries with automatic AI emotion detection |
| 😊 Mood Tracking | Daily mood logs with 7-day insights and charts |
| 🤖 AI Chatbot | Groq-hosted (`openai/gpt-oss-120b`) mental health companion |
| 🧠 CBT Exercises | Cognitive Behavioral Therapy exercise library |
| 📅 Appointments | Patient books, therapist confirms/completes sessions |
| 👨‍⚕️ Therapist Directory | Browse & review verified therapists |
| 🔔 Notifications | In-app notifications for appointments, crisis events, reports |
| 📧 Weekly Reports | Auto-generated weekly wellness reports emailed to guardians |
| 🚨 Crisis Detection | Keyword-based crisis detection triggers notifications |
| 🛡️ Admin Panel | User management, crisis dashboard, therapist verification (CV + photo review on the web) |
| 🩺 Therapist onboarding | Therapists sign up, upload a CV and photo; an admin approves before patients can see them |
| 💬 WhatsApp contact | Approved therapists list a WhatsApp number; the mobile Care screen opens a chat with them |

---

## 2. Technology Stack

### Backend
| Layer | Technology | Version |
|---|---|---|
| Runtime | Node.js | LTS |
| Framework | **NestJS** | v11 |
| Language | **TypeScript** | ^5.7 |
| ORM | **Prisma** | v6 |
| Database | **PostgreSQL** | (via Neon) |
| Authentication | **Passport.js** (Local, JWT, Refresh JWT, Google OAuth2) | v11 |
| Password hashing | **Argon2** | ^0.44 |
| JWT | `@nestjs/jwt` | ^11 |
| Scheduled jobs | `@nestjs/schedule` (Cron) | ^6 |
| Email | **Nodemailer** | ^9 |
| AI Chatbot | **Groq** chat completions (`openai/gpt-oss-120b`, OpenAI-compatible REST) | REST |
| Emotion detection | **HuggingFace Inference API** (`j-hartmann/emotion-english-distilroberta-base`) | REST |
| API docs | **Swagger / OpenAPI** | ^11 |
| Validation | `class-validator` + `class-transformer` | ^0.14 / ^0.5 |
| HTTP Server | Express (via `@nestjs/platform-express`) | ^5 |

### Frontend
| Layer | Technology | Version |
|---|---|---|
| Framework | **Next.js** (App Router) | 16.2.10 |
| Language | **TypeScript** | ^5 |
| React | React + React DOM | 19.2.4 |
| State management | **Zustand** (with `persist` middleware) | ^5 |
| Server state / caching | **TanStack Query (React Query)** | ^5 |
| HTTP client | **Axios** | ^1.18 |
| Forms | **React Hook Form** + **Zod** (validation) | ^7 / ^4 |
| Animations | **GSAP** | ^3.15 |
| Smooth scroll | **Lenis** | ^1.3 |
| 3D / WebGL | **Three.js** | ^0.185 |
| Icons | **Lucide React** | ^1.24 |
| CSS | Vanilla CSS (globals.css with CSS variables) + Tailwind v4 |

---

## 3. High-Level Architecture

```
┌─────────────────────────────────────────────┐
│              BROWSER (Client)               │
│   Next.js App Router (Port 3000)            │
│   ┌───────────┐  ┌──────────────────────┐   │
│   │ Zustand   │  │  TanStack Query      │   │
│   │ authStore │  │  (server state cache)│   │
│   └───────────┘  └──────────────────────┘   │
│           │               │                 │
│           └──── Axios API client ───────────┤
└──────────────────────────┬──────────────────┘
                           │ HTTP/REST (Bearer JWT)
                           │ CORS origin = FRONTEND_URL
┌──────────────────────────▼──────────────────┐
│           NestJS API (Port 8001)            │
│                                             │
│  [ValidationPipe] [GlobalExceptionFilter]   │
│  [Swagger at /api/docs]                     │
│                                             │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────────┐  │
│  │Auth  │ │User  │ │Journal│ │Chatbot   │  │
│  │Module│ │Module│ │Module │ │Module    │  │
│  └──────┘ └──────┘ └──────┘ └──────────┘  │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────────┐  │
│  │Mood  │ │Appt  │ │CBT   │ │Therapist │  │
│  │Module│ │Module│ │Module │ │Module    │  │
│  └──────┘ └──────┘ └──────┘ └──────────┘  │
│  ┌──────┐ ┌──────┐ ┌─────────────────────┐ │
│  │Report│ │Admin │ │NotificationModule   │ │
│  │Module│ │Module│ │(Global shared svc)  │ │
│  └──────┘ └──────┘ └─────────────────────┘ │
│                    │                        │
│             PrismaModule (global)           │
└────────────────────┬────────────────────────┘
                     │ Prisma Client (SQL)
┌────────────────────▼────────────────────────┐
│       PostgreSQL (Neon)                     │
│  Tables: users, journal_entries, mood_logs  │
│  chat_sessions, chat_messages, appointments │
│  cbt_exercises, exercise_completions        │
│  weekly_reports, notifications, ...        │
└─────────────────────────────────────────────┘
                     
External services called BY the backend:
  ┌──────────────────────────────────────────┐
  │ HuggingFace Inference API                │
  │  model: emotion-english-distilroberta    │
  │  → used in Journal & Chatbot services   │
  │                                          │
  │ Groq API (openai/gpt-oss-120b)           │
  │  → Chatbot service                       │
  │                                          │
  │ Google OAuth 2.0                         │
  │  → Auth module (Passport Google)         │
  │                                          │
  │ SMTP (Gmail)                             │
  │  → ReportService → weekly emails        │
  └──────────────────────────────────────────┘
```

---

## 4. Database / Data Model

Database: **PostgreSQL** via **Prisma ORM**. Schema file: `backend/prisma/schema.prisma`.

### Enums

| Enum | Values |
|---|---|
| `Role` | `PATIENT`, `THERAPIST`, `GUARDIAN`, `ADMIN` |
| `AppointmentStatus` | `PENDING`, `CONFIRMED`, `COMPLETED`, `CANCELLED` |
| `SessionType` | `ONLINE`, `IN_PERSON` |
| `EmotionLabel` | `joy`, `sadness`, `anger`, `fear`, `disgust`, `surprise`, `neutral` |
| `ReportStatus` | `GENERATED`, `SENT` |
| `VerificationStatus` | `NOT_SUBMITTED`, `PENDING`, `APPROVED`, `REJECTED` (therapist application; `APPROVED` ⇔ `isVerified`) |
| `TherapistDocumentKind` | `CV`, `PHOTO` |

### Core Models & Relationships

```
User (users)
 ├── id: UUID (PK)
 ├── email: String (unique)
 ├── name: String
 ├── password: String? (nullable — null for Google-only users)
 ├── hashedRefreshToken: String? (hashed with Argon2 for refresh token rotation)
 ├── role: Role (default PATIENT)
 ├── profileImage, phone, isActive, createdAt, updatedAt
 │
 ├── 1:1  PatientProfile   (patient-specific data: DOB, gender, conditions)
 ├── 1:1  TherapistProfile (bio, specializations, qualifications, fee, schedule, rating)
 ├── 1:1  GuardianLink     (patient→guardian mapping: email, name, phone, relationship)
 ├── 1:M  JournalEntry     (owned journal entries)
 ├── 1:M  MoodLog          (daily mood logs)
 ├── 1:M  ChatSession      (chatbot sessions)
 ├── M:M  Appointment      (as patient OR as therapist)
 ├── 1:M  ExerciseCompletion
 ├── 1:M  WeeklyReport (as patient)
 └── 1:M  WeeklyReport (as guardian recipient)

JournalEntry (journal_entries)
 ├── userId: FK→User
 ├── title?, content
 ├── detectedEmotion: EmotionLabel? (set by HuggingFace API)
 ├── emotionScore: Float?
 ├── isCrisis: Boolean (set by keyword scanner)
 ├── therapistComment?, isReviewed
 └── timestamps

MoodLog (mood_logs)
 ├── userId: FK→User
 ├── mood: EmotionLabel
 ├── intensity: Int (1–10)
 ├── note?
 ├── isCrisis: Boolean (note matched the shared crisis check)
 ├── detectedEmotion?: EmotionLabel, emotionScore?: Float (tone of the note from the emotion model; null if no note or the model was unavailable; never replaces `mood`)
 └── loggedAt

ChatSession (chat_sessions)
 ├── userId: FK→User
 ├── title?, createdAt, endedAt?
 └── 1:M→ChatMessage

ChatMessage (chat_messages)
 ├── sessionId: FK→ChatSession
 ├── role: String ("user" | "assistant")
 ├── content
 ├── detectedEmotion?, emotionScore?
 ├── isCrisis: Boolean
 └── createdAt

Appointment (appointments)
 ├── patientId: FK→User
 ├── therapistId: FK→User
 ├── scheduledAt, duration (min), sessionType
 ├── status: AppointmentStatus
 ├── notes?, therapistNotes?, meetingLink?
 └── timestamps

CbtExercise (cbt_exercises)
 ├── title, description, category
 ├── steps: String[]
 ├── duration?, difficulty, isActive
 └── 1:M→ExerciseCompletion

ExerciseCompletion (exercise_completions)
 ├── userId: FK→User
 ├── exerciseId: FK→CbtExercise
 ├── completedAt, feedback?, rating?
 └── UNIQUE(userId, exerciseId)   ← prevents double-completion

WeeklyReport (weekly_reports)
 ├── patientId, guardianId?, guardianEmail
 ├── weekStartDate, weekEndDate
 ├── dominantEmotion?, averageMoodScore?
 ├── totalMoodLogs, totalJournalEntries, crisisEventsCount
 ├── totalChatSessions, exercisesCompleted, appointmentsHeld
 ├── therapistSummary?, status: ReportStatus
 └── sentAt?

TherapistProfile (therapist_profiles) — application fields
 ├── whatsappNumber?: String (international digits only, e.g. 923001234567)
 ├── verificationStatus: VerificationStatus (default NOT_SUBMITTED)
 ├── submittedAt?, reviewedAt?, reviewNote? (admin's rejection reason; never in public responses)
 └── 1:M→TherapistDocument

TherapistConnection (therapist_connections)   ← a patient's link to a therapist outside a booking
 ├── patientId, therapistId: FK→User (cascade), UNIQUE(patientId, therapistId)
 ├── contactedAt?: tapped "Chat on WhatsApp" (therapist sees the name only; grants NO access)
 ├── sharedAt?: patient chose to share records (grants read access, like a confirmed appointment; null = not shared)
 └── createdAt, updatedAt

User.onboardingCompletedAt?: DateTime          ← mobile guided tour finished or skipped (shown once)

TherapistDocument (therapist_documents)       ← uploaded files, stored IN the database
 ├── therapistProfileId: FK→TherapistProfile (cascade delete)
 ├── kind: TherapistDocumentKind (CV | PHOTO), UNIQUE(therapistProfileId, kind)
 ├── fileName, mimeType (sniffed from the bytes), size
 ├── data: Bytes (never selected in list queries)
 └── createdAt

TherapistReview (therapist_reviews)
 ├── therapistProfileId: FK→TherapistProfile
 ├── patientId: String
 ├── rating: Int, comment?
 └── createdAt

QuestionnaireResponse (questionnaire_responses)
 ├── userId: FK→User, type: QuestionnaireType (PHQ9|GAD7|OCIR|DASS21)
 ├── answers: Json, score: Int, severityLabel, subscores?: Json
 └── createdAt

ScreeningSignal (screening_signals)          ← derived signals only, deleted after 30 days
 ├── userId: FK→User, modality: ScreeningModality (FACIAL|VOICE|TEXT)
 ├── payload: Json   (numbers/labels; never image, audio, transcript or text)
 └── createdAt

RiskAssessment (risk_assessments)            ← rule-based risk indicator, not a diagnosis
 ├── userId: FK→User
 ├── depressionRisk?, anxietyRisk?, stressRisk?, ocdRisk?: Int (0–100; null = no relevant input)
 ├── crisisFlag: Boolean, confidence: "high"|"low", inputsUsed: String[]
 ├── breakdown: Json (per-condition, per-source contributions, recommendations)
 └── computedAt

Notification (notifications)
 ├── userId: String (FK-like, but no relation constraint)
 ├── title, message, type
 ├── relatedUserId?: String   (CRISIS_ALERT: the patient concerned)
 ├── isRead: Boolean
 └── createdAt
```

---

## 5. Backend — NestJS

### 5.1 Module Map

The root module (`AppModule`) imports all feature modules. `PrismaModule` and `NotificationModule` are **global** — their services are available everywhere without re-importing.

```
AppModule
 ├── ConfigModule (global, loads .env)
 ├── PrismaModule (global)
 ├── NotificationModule (global)
 ├── ScheduleModule (cron jobs)
 ├── AuthModule
 ├── UserModule
 ├── TherapistModule
 ├── AppointmentModule
 ├── JournalModule
 ├── MoodModule
 ├── ChatbotModule
 ├── CbtModule
 ├── ReportModule
 ├── AdminModule
 ├── QuestionnaireModule
 └── ScreeningModule
```

Entry point: `src/main.ts` — bootstraps the NestJS app on **port 8001**.
- CORS is enabled for `FRONTEND_URL` (default `http://localhost:3000`), with `credentials: true`.
- `GlobalExceptionFilter` registered **before** `ValidationPipe` to intercept all errors.
- `ValidationPipe` with `whitelist: true` + `forbidNonWhitelisted: true` strips unknown request fields.
- Swagger UI served at `/api/docs`.

---

### 5.2 Authentication System

Authentication uses **4 Passport strategies** + **dual JWT tokens**:

#### Strategies

| Strategy | Guard | Trigger | Purpose |
|---|---|---|---|
| `LocalStrategy` | `LocalAuthGuard` | `POST /auth/signin` | Validates email + password |
POST /auth/admin/signin    → Admin login page only: same body as /auth/signin, but 403 unless the account is ADMIN. /auth/signin and Google sign-in refuse ADMIN accounts (403 / redirect to /admin/login). Web page: /admin/login
| `JwtStrategy` | `JwtAuthGuard` | Any protected endpoint | Validates access token from `Authorization: Bearer <token>` |
| `RefreshStrategy` | `RefreshAuthGuard` | `POST /auth/refresh` | Validates the refresh token sent in the JSON **body** field `refresh` (not a Bearer header), checks Argon2 hash against DB |
| `GoogleStrategy` | `GoogleAuthGuard` | `GET /auth/google/login` + callback | Google OAuth2 PKCE flow |

#### Token System

- **Access Token** — short-lived JWT (`sub: userId, role`). Signed with `JWT_SECRET`. Used for all API calls.
- **Refresh Token** — long-lived JWT. Signed with `JWT_REFRESH_SECRET`. Stored **hashed (Argon2)** in the `hashedRefreshToken` column of the `users` table.
  - On each refresh, a **new pair** is generated (token rotation). The old hash is overwritten.
  - On sign-out, `hashedRefreshToken` is set to `null`.

#### Auth Endpoints

```
POST /auth/signup          → Register new user (returns user data, no tokens). Optional `role`: PATIENT (default) or THERAPIST only; a THERAPIST gets an unverified TherapistProfile. The email must pass `assertRealisticEmail` (see §5.5)
POST /auth/signin          → Login with email+password → { id, name, role, accessToken, refreshToken }
POST /auth/refresh         → Rotate tokens using refresh token
POST /auth/signout         → Invalidate refresh token (JWT-protected)
GET  /auth/google/login    → Redirect to Google consent screen
GET  /auth/google/callback → Google callback → redirects frontend to /callback?accessToken=...&refreshToken=...
GET  /auth/protected       → Demo protected route (ADMIN or THERAPIST only)
```

#### Google OAuth Flow

1. Browser hits `GET /auth/google/login` → redirected to Google.
2. Google redirects back to `GET /auth/google/callback`.
3. `GoogleStrategy.validate()` calls `authService.validateGoogleUser()` — if email exists, returns existing user; otherwise creates a new user (no password set).
4. `authService.login()` is called → generates tokens.
5. Backend redirects browser to: `FRONTEND_URL/callback?userId=...&accessToken=...&refreshToken=...&role=...`
6. The `/callback` Next.js page reads query params and writes them to Zustand/localStorage.

---

### 5.3 RBAC — Role-Based Access Control

#### Roles

| Role | Who | Access |
|---|---|---|
| `PATIENT` | End user (student) | Own journals, mood logs, chatbot, CBT exercises, book appointments |
| `THERAPIST` | Mental health professional | View patient journals/moods (their patients), confirm/complete appointments, add journal comments |
| `GUARDIAN` | Parent/guardian of a patient | Receives weekly email reports. Limited platform access |
| `ADMIN` | Platform administrator | Full user management, crisis dashboard, therapist verification, all reports, CBT exercise creation |

#### Implementation

Two NestJS artifacts implement RBAC:

**1. `@Roles()` decorator** (`src/auth/decorators/roles.decorator.ts`):
```typescript
export const ROLES_KEY = 'roles';
export const Roles = (...roles: Role[]) => SetMetadata(ROLES_KEY, roles);
```
Sets metadata on a route handler listing which roles are permitted.

**2. `RolesGuard`** (`src/auth/guards/roles/roles.guard.ts`):
```typescript
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<Role[]>(ROLES_KEY, [
      context.getHandler(), context.getClass(),
    ]);
    if (!requiredRoles) return true; // no @Roles → open to all authenticated users
    const user = context.switchToHttp().getRequest().user;
    return requiredRoles.some((role) => user.role === role);
  }
}
```

**Pattern for protecting an endpoint:**
```typescript
@Roles(Role.THERAPIST)           // 1. Set allowed roles
@UseGuards(JwtAuthGuard, RolesGuard)  // 2. First verify JWT, then check role
@Get('patient/:patientId')
getPatientEntries(...) { ... }
```

**Controller-level protection** (all routes in controller locked to one role):
```typescript
@Roles(Role.ADMIN)
@UseGuards(JwtAuthGuard, RolesGuard)
@Controller('admin')
export class AdminController { ... }
```

#### RBAC Matrix

| Endpoint Group | PATIENT | THERAPIST | GUARDIAN | ADMIN |
|---|:---:|:---:|:---:|:---:|
| Own profile (GET/PATCH) | ✅ | ✅ | ✅ | ✅ |
| Set guardian link | ✅ | ❌ | ❌ | ❌ |
| Get their patients | ❌ | ✅ | ❌ | ❌ |
| Get all users | ❌ | ❌ | ❌ | ✅ |
| Create journal | ✅ | ❌ | ❌ | ❌ |
| Read own journals | ✅ | ❌ | ❌ | ❌ |
| Read patient journals | ❌ | ✅ | ❌ | ❌ |
| Comment on journal | ❌ | ✅ | ❌ | ❌ |
| Log mood | ✅ | ❌ | ❌ | ❌ |
| View mood insights | ✅ | ✅ | ❌ | ❌ |
| View patient moods | ❌ | ✅ | ❌ | ❌ |
| Create appointment | ✅ | ❌ | ❌ | ❌ |
| Confirm appointment | ❌ | ✅ | ❌ | ❌ |
| Complete appointment | ❌ | ✅ | ❌ | ❌ |
| Cancel appointment | ✅ | ✅ | ❌ | ❌ |
| Chatbot (all) | ✅ | ✅ | ❌ | ❌ |
| CBT: list exercises | ✅ | ✅ | ❌ | ✅ |
| CBT: complete exercise | ✅ | ❌ | ❌ | ❌ |
| CBT: create exercise | ❌ | ❌ | ❌ | ✅ |
| Browse therapists | 🌐 public | 🌐 public | 🌐 public | 🌐 public |
| Submit review | ✅ | ❌ | ❌ | ❌ |
| Verify therapist | ❌ | ❌ | ❌ | ✅ |
| Admin dashboard | ❌ | ❌ | ❌ | ✅ |
| Crisis events | ❌ | ❌ | ❌ | ✅ |
| My reports | ✅ | ❌ | ❌ | ❌ |
| Patient reports | ❌ | ✅ | ❌ | ❌ |
| All reports | ❌ | ❌ | ❌ | ✅ |
| My notifications | ✅ | ✅ | ❌ | ✅ |
| Questionnaires: submit / own history | ✅ | ❌ | ❌ | ❌ |
| Questionnaires: a patient's history | ❌ | ✅ (linked) | ❌ | ❌ |
| Screening: analyze / assess / own history | ✅ | ❌ | ❌ | ❌ |
| Screening: a patient's history | ❌ | ✅ (linked) | ❌ | ❌ |

---

### 5.4 Feature Modules & APIs

#### `AuthModule` — `/auth`

| Method | Path | Guard | Description |
|---|---|---|---|
| POST | `/auth/signup` | None | Register user |
| POST | `/auth/signin` | `LocalAuthGuard` | Login → tokens |
| POST | `/auth/refresh` | `RefreshAuthGuard` | Rotate tokens |
| POST | `/auth/signout` | `JwtAuthGuard` | Clear refresh token |
| GET | `/auth/google/login` | `GoogleAuthGuard` | Start OAuth |
| GET | `/auth/google/callback` | `GoogleAuthGuard` | OAuth callback |

---

#### `UserModule` — `/user`

| Method | Path | Guard | Description |
|---|---|---|---|
| GET | `/user/profile` | JWT | Get own full profile (includes patientProfile, therapistProfile, guardianLink) |
| PATCH | `/user/profile` | JWT | Update profile (uses Prisma `$transaction` to upsert sub-profiles) |
| POST | `/user/guardian` | JWT + PATIENT | Set guardian link |
| GET | `/user/patients` | JWT + THERAPIST | The therapist's patients: `{id, name, access, viaAppointment, sharedAt, contactedAt, lastSessionAt}` plus `email`/`profileImage`/`patientProfile` only when `access` is true. `access` = CONFIRMED/COMPLETED appointment or the patient shares records; patients who only tapped WhatsApp are listed with `access: false` and their name only |
| POST | `/user/onboarding/complete` | JWT | Marks the mobile guided tour finished/skipped (`onboardingCompletedAt`), so it is not shown again |
| GET | `/user/all` | JWT + ADMIN | Get all users |

**Profile Update Transaction:** `updateProfile` uses a Prisma `$transaction` to atomically update the base `User` record and upsert the role-specific sub-profile (`PatientProfile` or `TherapistProfile`) in a single DB transaction.

---

#### `TherapistModule` — `/therapist`

| Method | Path | Guard | Description |
|---|---|---|---|
| GET | `/therapist` | None (public) | List verified therapists (filter by `?specialization=`) |
| GET | `/therapist/:id` | None (public) | Get therapist profile + reviews |
| POST | `/therapist/review/:therapistProfileId` | JWT + PATIENT | Submit review (must have completed appointment first) |
| PATCH | `/therapist/verify/:userId` | JWT + ADMIN | Mark therapist as verified (also sets `verificationStatus: APPROVED`; prefer the application review below) |
| GET | `/therapist/:id/photo` | None (public) | Photo of an **approved** therapist only (404 otherwise) |
| GET | `/therapist/connections/me` | JWT + PATIENT | The patient's connections: `{therapistProfileId, name, specializations, photoUrl, contactedAt, sharedAt}` |
| POST | `/therapist/:id/contact` | JWT + PATIENT | Records a "Chat on WhatsApp" tap (`:id` = profile id, approved therapists only). Notifies the therapist the first time (`PATIENT_CONTACT`). Grants **no** access to records |
| PUT | `/therapist/:id/share` | JWT + PATIENT | Body `{share: boolean}`: the patient shares (or stops sharing) their journal, check-ins, screening, questionnaires and reports with this therapist. Turning it on notifies them (`RECORDS_SHARED`) |
| GET | `/therapist/application/me` | JWT + THERAPIST | Own application: profile fields, status, review note, document metadata |
| PUT | `/therapist/application` | JWT + THERAPIST | Submit / resubmit: `{bio, specializations[], qualifications[], experienceYears, consultationFee?, whatsappNumber, cv?, photo?}`; files are `{fileName, data: base64}` (CV: PDF/JPG/PNG ≤ 5 MB, photo: JPG/PNG ≤ 2 MB, type sniffed from the bytes). CV and photo required on first submission. Sets `PENDING`, `isVerified: false`, notifies admins (`THERAPIST_APPLICATION`). 409 if already approved. Body limit 15 MB |
| GET | `/admin/therapist-applications` | JWT + ADMIN | List applications (`?status=PENDING\|APPROVED\|REJECTED\|NOT_SUBMITTED`; default: all submitted) |
| GET | `/admin/therapist-applications/:userId` | JWT + ADMIN | One application with user details and document metadata |
| GET | `/admin/therapist-applications/documents/:documentId` | JWT + ADMIN | Streams the CV or photo (inline, `no-store`) |
| PATCH | `/admin/therapist-applications/:userId/approve` | JWT + ADMIN | `APPROVED` + `isVerified: true`; notifies the therapist (`THERAPIST_APPROVED`) |
| PATCH | `/admin/therapist-applications/:userId/reject` | JWT + ADMIN | Body `{reason}` (5–1000 chars) → `REJECTED`, `isVerified: false`, reason stored and sent to the therapist (`THERAPIST_REJECTED`). Also used to revoke an approval |

**Public responses:** `GET /therapist` and `GET /therapist/:id` return approved therapists only, include `whatsappNumber` and `photoUrl` (a path such as `/therapist/<id>/photo`, or null), and omit `reviewNote`, `submittedAt`, `reviewedAt`. Document bytes are never included.

**Review guard logic:** Before creating a review, `TherapistService.submitReview()` queries for a `COMPLETED` appointment between the patient and therapist. Throws `BadRequestException` if none found.

**Rating recalculation:** After a new review, the service runs `prisma.therapistReview.aggregate({ _avg: { rating: true } })` and updates `TherapistProfile.rating` and `totalReviews`.

---

#### `AppointmentModule` — `/appointment`

| Method | Path | Guard | Description |
|---|---|---|---|
| POST | `/appointment` | JWT + PATIENT | Book appointment (status: PENDING). The therapist must be an **approved**, active therapist, else 404: a confirmed booking links them to the patient's records, so it must not bypass admin review |
| GET | `/appointment/my` | JWT | Get appointments (role-aware: therapist sees theirs, patient sees theirs) |
| PATCH | `/appointment/:id/confirm` | JWT + THERAPIST | Confirm → CONFIRMED; notifies patient |
| PATCH | `/appointment/:id/cancel` | JWT | Cancel → CANCELLED; either party; notifies the other |
| PATCH | `/appointment/:id/complete` | JWT + THERAPIST | Complete → COMPLETED; can add `therapistNotes` and `meetingLink` |

**Ownership verification:** A private `findAndVerifyTherapist()` helper checks the appointment exists AND `therapistId` matches the JWT user before allowing confirm/complete.

---

#### `JournalModule` — `/journal`

| Method | Path | Guard | Description |
|---|---|---|---|
| POST | `/journal` | JWT | Create entry → runs AI emotion detection + crisis check |
| GET | `/journal/my` | JWT | Paginated own entries (`?page=&limit=`) |
| GET | `/journal/:id` | JWT | Get single entry (ownership-verified with `findFirst({where: {id, userId}})`) |
| PATCH | `/journal/:id` | JWT | Update own entry |
| DELETE | `/journal/:id` | JWT | Delete own entry |
| GET | `/journal/patient/:patientId` | JWT + THERAPIST | Read a linked patient's entries (paginated); 403 if not linked |
| PATCH | `/journal/:id/comment` | JWT + THERAPIST | Add therapist comment to a linked patient's entry, mark `isReviewed: true`; 403 if not linked |

**Emotion detection flow (on journal create):**
1. `JournalService.detectEmotion(content)` — calls HuggingFace `emotion-english-distilroberta-base`.
2. Returns `{ emotion: EmotionLabel, score: Float }`.
3. `checkCrisis(content)` — scans 10 predefined crisis keywords (case-insensitive).
4. If crisis: creates a `CRISIS_DETECTED` notification for the user.
5. Stores `detectedEmotion`, `emotionScore`, `isCrisis` on the journal entry.

**Cross-user protection:** All `getOne`, `update`, `delete` operations use `findFirst({ where: { id, userId } })` — this atomically verifies ownership and prevents IDOR (Insecure Direct Object Reference) attacks.

---

#### `MoodModule` — `/mood`

| Method | Path | Guard | Description |
|---|---|---|---|
| POST | `/mood` | JWT + PATIENT | Log mood (`mood: EmotionLabel`, `intensity: 1–10`, `note?`). The note's tone is read by the emotion model (`detectedEmotion`/`emotionScore`, null on failure, shown beside the chosen mood, never replacing it). The note goes through the shared crisis check whatever mood is picked; on a hit the log is saved with `isCrisis: true`, the response adds `crisisSupport` (helpline text), and the patient (`CRISIS_DETECTED`) and linked therapists (`CRISIS_ALERT`, "a mood check-in") are notified |
| GET | `/mood/my` | JWT | Get own logs (optional `?from=&to=` date filter) |
| GET | `/mood/insights` | JWT | 7-day aggregated insights |
| GET | `/mood/patient/:patientId` | JWT + THERAPIST | View a linked patient's logs (incl. note tone and crisis flag); 403 if not linked |

**Insights response shape:**
```json
{
  "totalLogs": 14,
  "dominantEmotion": "sadness",
  "averageIntensity": 5.3,
  "emotionBreakdown": { "sadness": 6, "joy": 4, "anger": 4 },
  "dailyAverages": [
    { "date": "2026-09-20", "averageIntensity": 4.5, "logCount": 2 },
    ...
  ]
}
```

---

#### `ChatbotModule` — `/chatbot`

| Method | Path | Guard | Description |
|---|---|---|---|
| POST | `/chatbot/session` | JWT | Start a new chat session |
| GET | `/chatbot/sessions` | JWT | List own sessions |
| GET | `/chatbot/session/:sessionId` | JWT | Get session + messages |
| DELETE | `/chatbot/session/:sessionId` | JWT | Delete session |
| POST | `/chatbot/message` | JWT | Send message → AI reply |

**`sendMessage` flow:**
1. Verify session ownership (`findFirst({ where: { id: sessionId, userId } })`).
2. Detect emotion via HuggingFace.
3. Check crisis keywords.
4. **If crisis:** save crisis messages to DB, create notification, return `CRISIS_RESPONSE` (hardcoded empathetic message + Umang helpline).
5. **If not crisis:** fetch the **latest** 10 messages as history (newest-first from the DB, then reversed to chronological), build the OpenAI-style messages array (system prompt + history + new message), call Groq (`groqChat` in `src/common/groq.ts`).
6. Save user + assistant messages to DB. (On a crisis, linked therapists are also alerted; see `NotificationModule`.)
7. Return `{ reply, detectedEmotion, emotionScore, isCrisis }`.

**System prompt context:** The prompt is domain-specific — it tells the model it is a mental health companion for Pakistani students, to use CBT techniques, to never diagnose, and to refer users to therapists or the Umang helpline when distressed.

---

#### `CbtModule` — `/cbt`

| Method | Path | Guard | Description |
|---|---|---|---|
| GET | `/cbt` | JWT | List active exercises (filter by `?category=&difficulty=`) |
| GET | `/cbt/:id` | JWT | Get single exercise |
| POST | `/cbt` | JWT + ADMIN | Create exercise |
| GET | `/cbt/completions/my` | JWT | Get own completions (includes exercise data) |
| POST | `/cbt/:id/complete` | JWT + PATIENT | Mark exercise complete (one-time; unique constraint prevents duplicates) |

---

#### `ReportModule` — `/report`

| Method | Path | Guard | Description |
|---|---|---|---|
| GET | `/report/my` | JWT | Get own weekly reports (patients) |
| GET | `/report/all` | JWT + ADMIN | Get all reports |
| GET | `/report/patient/:patientId` | JWT + THERAPIST | Get a linked patient's reports; 403 if not linked |

**Therapist ↔ patient link (`src/common/patient-access.ts`).** A therapist may read a patient's records and receives their crisis alerts when they share a CONFIRMED/COMPLETED appointment **or** the patient shares records with them (`TherapistConnection.sharedAt`). A WhatsApp tap alone never grants access. `isTherapistLinked` / `assertTherapistPatientLink` / `linkedTherapistIds` are the single source of this rule for journal, mood, reports, questionnaires, screening and crisis alerts. (Before 2026-10-09 the journal, mood and report patient endpoints and the journal comment endpoint had no link check.)

**Cron Job (`@Cron('0 0 * * 0')` — every Sunday midnight):**
1. Find all active patients who have a `GuardianLink`.
2. For each patient, run `generateAndSendReport()`:
   - Collect: mood logs, journal entries, chat sessions, exercise completions, completed appointments for the past 7 days.
   - Count crisis events (isCrisis=true journals + chat messages).
   - Calculate dominant emotion + average mood score.
   - Save `WeeklyReport` to DB (`status: GENERATED`).
   - Send HTML email via Nodemailer to guardian email.
   - Update report `status: SENT`, `sentAt: now`.
   - Create in-app notification for the patient.
3. Email failure does NOT crash the per-patient loop — report stays `GENERATED`.

---

#### `AdminModule` — `/admin`

> All routes are class-level guarded: `@Roles(Role.ADMIN) @UseGuards(JwtAuthGuard, RolesGuard)`

| Method | Path | Description |
|---|---|---|
| GET | `/admin/users` | All users (filter `?role=&isActive=`) |
| GET | `/admin/dashboard` | Platform stats: total users, patients, therapists, sessions, journals, crisis events, appointments |
| PATCH | `/admin/user/:id/deactivate` | Soft-delete: sets `isActive: false` |
| GET | `/admin/crisis` | All crisis journals, crisis chat messages and crisis mood check-ins (`crisisMoodLogs`) |

---

#### `QuestionnaireModule` — `/questionnaire`

Standardized self-report screening instruments (PHQ-9, GAD-7, OCI-R, DASS-21), scored by fixed published formulas (`src/questionnaire/scoring.ts`) — no AI, nothing trained. Results are **screening results, not diagnoses**.

| Method | Path | Guard | Description |
|---|---|---|---|
| GET | `/questionnaire/:type` | JWT | Item text + answer options (`PHQ9`, `GAD7`, `OCIR`, `DASS21`) |
| POST | `/questionnaire/:type/submit` | JWT + PATIENT | Body `{answers: number[]}` → validates count/range, stores `QuestionnaireResponse`, returns score, `severityLabel`, `subscores` (DASS-21/OCI-R), `crisisFlag`, `disclaimer` |
| GET | `/questionnaire/history` | JWT + PATIENT | Own submissions, newest first (`?type=`) |
| GET | `/questionnaire/history/:userId` | JWT + THERAPIST | A patient's submissions; requires a CONFIRMED/COMPLETED appointment with them, else 403 |

**Crisis safety:** a non-zero PHQ-9 item 9 answer sets `crisisFlag`, adds Umang helpline text to the response and creates a `CRISIS_DETECTED` notification.

#### `ScreeningModule` — `/screening`

Multimodal screening inputs and the rule-based fusion layer. **All models are pretrained and used for inference only** (nothing is trained or fine-tuned); outputs are a *risk indicator* / screening result, not a diagnosis. The raw input (typed text, transcript, audio, image) is returned to the caller and **never stored**; only *derived* signals (numbers and labels) are kept in `ScreeningSignal` for 30 days so fusion can combine whichever modes the user has provided. The exact weighting scheme, caps, windows, limitations and references are in `FUSION_METHODOLOGY.md`.

| Method | Path | Guard | Description |
|---|---|---|---|
| POST | `/screening/analyze-text` | JWT + PATIENT | Body `{text}` (3–5000 chars) → `{available, reason?, sentiment, emotionalTone, depressionLanguageScore, anxietyLanguageScore, stressLanguageScore, unavailableSignals, crisisFlag, crisisSupport?, models, note}` |
| POST | `/screening/analyze-voice` | JWT + PATIENT | Body `{audio: base64, language?}` (up to ~10 MB decoded, 120 s) → forwarded to the ML service (Whisper) → `{transcript, duration, language, languageProbability, speakingRate, pauseCount, textAnalysis, models, note}` |
| POST | `/screening/analyze-face` | JWT + PATIENT | Body `{image: base64}` (≤ 5 MB decoded) → forwarded to the ML service (MediaPipe + DeepFace) → `{emotion, emotionScores, eyeContact, blinkRate (null), headPose, models, note}`; stores the facial signal |
| POST | `/screening/assess` | JWT + PATIENT | Fuses the user's recent questionnaires (windows: PHQ-9/GAD-7 14 d, DASS-21 7 d, OCI-R 30 d) and stored signals (24 h) → persists a `RiskAssessment` → `{id, depressionRisk, anxietyRisk, stressRisk, ocdRisk, crisisFlag, confidence, inputsUsed, computedAt, breakdown, disclaimer}`. A risk is `null` when no relevant input exists. 422 if there is nothing to assess and no crisis flag. |
| GET | `/screening/history` | JWT + PATIENT | Own past assessments, **oldest first** (for the progress chart) |
| GET | `/screening/history/:userId` | JWT + THERAPIST | A patient's assessments; requires a CONFIRMED/COMPLETED appointment with them (shared `assertTherapistPatientLink`), else 403 |

- **Text models (Hugging Face Inference Providers, via `router.huggingface.co/hf-inference/models/...`):** emotion `j-hartmann/emotion-english-distilroberta-base`, sentiment `cardiffnlp/twitter-roberta-base-sentiment-latest`, and depression/anxiety/stress *language signals* from zero-shot NLI `MoritzLaurer/deberta-v3-base-zeroshot-v2.0` (0–1 scores; multi-label hypotheses such as "This person is feeling anxious, worried, or afraid."). Model ids are configurable (`HF_EMOTION_MODEL`, `HF_SENTIMENT_MODEL`, `HF_ZEROSHOT_MODEL`); the final choice is to be justified by the item-15 evaluation.
- **Fusion (rule-based, not a trained model):** per condition, `risk = Σ wᵢ·scoreᵢ / Σ wᵢ` over the sources present with weights questionnaire 0.70, text 0.20, facial 0.10 (renormalized, so missing inputs cost nothing). Questionnaire totals are mapped to 0–100 piecewise-linearly across their published severity bands. Without a validated questionnaire a risk is **capped at 60** and marked low-confidence; "book a therapist" is only recommended for questionnaire-backed risks. **Voice timing, eye contact and head pose are recorded but not scored.** `crisisFlag` comes from PHQ-9 item 9 or crisis keywords in analyzed text/speech and always produces an urgent helpline recommendation.
- **Storage/retention:** `ScreeningSignal` holds derived payloads only (no image/audio/transcript/text) and a daily cron (`03:00`) deletes rows older than 30 days. `RiskAssessment` rows are kept for the history view.
- **Failures are explicit, never faked:** a failed model call yields `null` for that signal and is listed in `unavailableSignals`; if every model fails, `available: false, reason: "model_unavailable"`.
- **English only (known limitation, scoping decision):** the text models are English-only. Voice input passes Whisper's *detected* language; anything other than `en` is transcribed but **not emotion-scored** (`available: false, reason: "non_english"`). Typed text uses a script check (non-Latin scripts are skipped); Roman-script non-English text such as Roman Urdu cannot be detected and is scored as English. The language is never forced.
- **Crisis safety net:** every analyzed text/transcript goes through the shared keyword check (`src/common/crisis.ts`, same list as journal and chatbot), independent of language and model availability. A hit sets `crisisFlag`, adds Umang helpline text and creates a `CRISIS_DETECTED` notification.
- Voice errors from the ML service map to HTTP 422 with a readable message (`invalid audio`, `too large`, `too long`, `no speech`); ML-service outages/misconfiguration map to 503.
- Large bodies: only `/screening/analyze-voice` accepts up to 15 MB JSON (see `main.ts`); every other route keeps the small default. Oversized or malformed bodies return 413/400 (handled in `GlobalExceptionFilter`).

#### `NotificationModule` — `/notification`

> Global module — `NotificationService` injected throughout the backend.

| Method | Path | Guard | Description |
|---|---|---|---|
| GET | `/notification/my` | JWT | Get own notifications (newest first) |
| PATCH | `/notification/:id/read` | JWT | Mark notification read (scoped to user) |

**Notification types created by the system:**
- `CRISIS_DETECTED` — journal, chatbot, mood check-in note, screening text/speech or PHQ-9 item 9 crisis (to the patient)
- `CRISIS_ALERT` — sent to each **linked therapist** (a CONFIRMED/COMPLETED appointment with the patient) when the patient triggers a crisis flag; names the patient and the kind of input, never the content; at most one per patient per therapist every 6 hours; carries `relatedUserId` = the patient. The therapist is also **emailed** (same Nodemailer/`MAIL_*` settings as the weekly reports, via `MailService`): fire-and-forget so a slow or broken mail server never delays or fails the patient's request; the subject has no patient name; the body names the patient and the kind of input but never the content, links to the web `/notifications` page and shows the Umang helpline; names are HTML-escaped. Set `CRISIS_EMAIL_ALERTS=false` to switch email off (in-app alerts continue)
- `PATIENT_CONTACT` — to a therapist the first time a patient taps "Chat on WhatsApp" (`relatedUserId` = the patient)
- `RECORDS_SHARED` — to a therapist when a patient turns on sharing
- `THERAPIST_APPLICATION` — to every active admin when a therapist submits (`relatedUserId` = the therapist)
- `THERAPIST_APPROVED` / `THERAPIST_REJECTED` — to the therapist after review (rejection includes the reason)
- `APPOINTMENT_CONFIRMED` — when therapist confirms
- `APPOINTMENT_CANCELLED` — when either party cancels
- `REPORT_SENT` — when weekly email is dispatched

---

### 5.5 Cross-Cutting Concerns

#### Global Exception Filter (`src/filters/http-exception.filter.ts`)

- Catches ALL exceptions (via `@Catch()` with no args).
- Returns consistent JSON: `{ statusCode, timestamp, path, message }`.
- For `HttpException` (NestJS built-in): extracts status + message.
- For unknown errors (Prisma crashes, network errors): logs internally, returns generic 500.
- **Never exposes raw DB/stack traces to clients.**

#### Global Validation Pipe

Configured in `main.ts`:
```typescript
new ValidationPipe({
  transform: true,       // auto-transform plain objects to DTO classes
  whitelist: true,       // strip properties not in DTO
  forbidNonWhitelisted: true, // throw 400 if unknown properties sent
})
```

#### Crisis keywords (`src/common/crisis.ts`)

One shared check for journal, chatbot, mood notes and screening text: plain phrases for self-harm **and harm to others** (`kill someone`, `hurt somebody`, …) plus word-boundary patterns for any target pronoun and common misspellings (`kil(l)(s) you/him/her/them/me/myself`, `hurt you/them`, `kys`), and threats of sexual or physical violence (`rape/stab/shoot/strangle/choke/murder <someone>`, `beat <someone> up`, `I will/gonna rape`). Abuse without a threat ("fuck you") is not a crisis; it shows up as the note's tone. "kms" is deliberately excluded (kilometres). Still keyword matching: unseen phrasing or heavy misspelling can be missed.

#### Email check (`src/common/email-check.ts`)

`assertRealisticEmail()` runs on sign-up and on the guardian link. Prototype level (it does not prove ownership; that needs an emailed code): rejects domains containing adult/abusive words (e.g. `sex.com`, which has a mail server), known throwaway inboxes, and domains with no MX record or a null MX (e.g. `didy.com`, `example.com`). A DNS failure other than "no mail server" (offline, timeout) allows the address so sign-up never breaks on a network blip.

#### Prisma Service (`src/prisma/`)

Extends `PrismaClient` and implements `onModuleInit` to call `this.$connect()`. Exported from a global `PrismaModule` so all feature modules get `PrismaService` injected.

---

### 5.6 External Integrations

#### HuggingFace Inference API (Inference Providers)

- **Endpoint:** `https://router.huggingface.co/hf-inference/models/<model>` (helpers in `src/common/huggingface.ts`). The former `api-inference.huggingface.co` host no longer exists; journal and chatbot were calling it and silently falling back to "neutral" until this was fixed.
- **Models:** emotion `j-hartmann/emotion-english-distilroberta-base` (journal, chatbot, screening); sentiment and zero-shot language signals for screening (see `ScreeningModule`).
- **Auth:** `Authorization: Bearer ${HUGGINGFACE_API_KEY}`. The token must be allowed to call Inference Providers: a classic **Read** token works; a *fine-grained* token needs the "Make calls to Inference Providers" permission, otherwise every call returns 403.
- **Response shapes (verified live 2026-09-26):** emotion and sentiment return nested `[[{label, score}, ...]]`; zero-shot returns a flat `[{label, score}, ...]` echoing the candidate labels exactly. The emotion model's response lists only the top 5 of its 7 labels. Parsers accept nested and flat shapes.
- **Score behavior to keep in mind:** zero-shot multi-label scores are strongly saturated (mostly near 0 or near 1) and the anxiety and stress hypotheses overlap, so treat them as coarse signals, not calibrated probabilities. The emotion model has no "stress" class (an overwhelmed-about-deadlines sentence scored "surprise").
- **Resilience:** journal/chatbot fall back to neutral/0.5 on 503, non-ok responses and network errors. Screening does not fake values: failed signals are `null` and listed in `unavailableSignals`.

#### Groq (chatbot)

- **Endpoint:** `https://api.groq.com/openai/v1/chat/completions` (OpenAI-compatible), helper `groqChat()` in `src/common/groq.ts`.
- **Model:** `openai/gpt-oss-120b` by default (`GROQ_MODEL` overrides). The Llama 3.3 70B model named in the original plan is no longer served by Groq; other chat models on the key at the time of writing: `openai/gpt-oss-20b`, `qwen/qwen3.8-27b`.
- **Reasoning models:** gpt-oss returns a separate `reasoning` field; only `message.content` is ever used, and it is never shown to users. `reasoning_effort: "low"` keeps replies fast (about 1 s) and the token budget is generous because hidden reasoning counts toward it.
- **Auth:** `Authorization: Bearer ${GROQ_API_KEY}`.
- **Fallback:** on any error (no key, non-2xx, timeout, empty reply) the canned fallback reply is returned and the endpoint does not fail. The backend logs `Groq chat error: ...`, so a bad key is visible in the log even though users see the fallback.

#### Google OAuth 2.0

- **Library:** `passport-google-oauth20`
- **Scopes:** `email`, `profile`
- **Config:** `clientID`, `clientSecret`, `callbackURL` from `.env`

#### Nodemailer (Gmail SMTP)

- **Used by:** `ReportService.sendReportEmail()`
- **Config:** `MAIL_HOST`, `MAIL_PORT`, `MAIL_USER`, `MAIL_PASS` from `.env`
- **Email content:** HTML table with weekly stats. Red row if crisis events > 0.

### 5.7 ML Service — `brainhealth-ml-service/` (multimodal screening)

Separate Python 3.12 FastAPI service (port 8002, bound to `127.0.0.1`). **Pretrained-model inference only** — nothing is trained or fine-tuned. It is internal: only the NestJS API calls it, authenticated with the `X-Internal-Key` header (`ML_SERVICE_KEY`). Outputs are signals for the rule-based fusion layer (a screening result, not a diagnosis).

| Method | Path | Description |
|---|---|---|
| GET | `/health` | `{status, modelsLoaded, face, voice}` |
| POST | `/analyze-face` | Body `{image: base64}` → `{emotion, emotionScores, eyeContact, blinkRate (always null), headPose{yaw,pitch,roll}, models, note}`, or `{error: "no_face_detected" \| "invalid_image" \| "image_too_large" \| "analysis_failed"}` |
| POST | `/analyze-voice` | Body `{audio: base64, language?}` → `{transcript, duration, language, languageProbability, speakingRate (wpm), pauseCount, models, note}`, or `{error: "invalid_audio" \| "audio_too_large" \| "audio_too_long" \| "no_speech_detected" \| "analysis_failed"}`. Transcript is never logged/stored. |

Models: MediaPipe Face Mesh (landmarks, iris, head pose from its 3D landmarks), DeepFace's pretrained emotion CNN, and OpenAI Whisper `base` via faster-whisper (multilingual). **Known limitation:** downstream emotion models are English-only, so non-English speech is transcribed but not emotion-scored. See the service README for setup.

---

---

## 6. Frontend — Next.js

### 6.1 Project Structure

```
brainhealth-frontend/src/
 ├── app/
 │   ├── layout.tsx            Root layout (Providers + global effects)
 │   ├── page.tsx              Landing page (public)
 │   ├── providers.tsx         React Query provider wrapper
 │   ├── globals.css           Global CSS with design tokens (CSS variables)
 │   ├── (auth)/               Auth route group (no layout wrapping)
 │   │   ├── login/page.tsx
 │   │   ├── signup/page.tsx
 │   │   └── callback/page.tsx  Google OAuth redirect handler
 │   ├── (dashboard)/          Dashboard route group (AuthGuard wrapped)
 │   │   ├── layout.tsx        AuthGuard + Navbar wrapper
 │   │   ├── journal/          Journal list + new + detail + edit pages
 │   │   ├── notifications/    Notification list (therapists see patient crisis alerts here)
│   │   ├── therapist/application/  Therapist: upload CV + photo, profile, WhatsApp; see review status
│   │   ├── admin/therapists/ Admin: review applications (photo, profile, inline CV), approve / reject
│   │   ├── therapist/patients/ Therapist: patients (can see records / contacted on WhatsApp) and their journal, check-ins, screening, questionnaires, weekly reports
 │   │   └── settings/         Profile settings page
 │   └── api/                  Next.js API routes (if any)
 │
 ├── components/
 │   ├── auth/                 Login/Signup form components
 │   ├── effects/              SmoothScroll (Lenis), CursorBubble, TransitionScribble
 │   ├── journal/              JournalCard, JournalEditor, etc.
 │   ├── landing/              Hero, Features, StatsMarquee, HorizontalScrollWords, Footer
 │   ├── layout/               Navbar, AuthGuard
 │   └── ui/                   Shared UI: Spinner, etc.
 │
 ├── hooks/
 │   ├── useAuth.ts            Read auth state from Zustand
 │   ├── useLogin.ts           Login mutation (React Query)
 │   ├── useSignup.ts          Signup mutation
 │   ├── useProfile.ts         Fetch /user/profile (React Query)
 │   ├── useUpdateProfile.ts   Update profile mutation
 │   ├── useJournals.ts        Fetch /journal/my (React Query)
 │   ├── useJournalDetail.ts   Fetch /journal/:id
 │   ├── useCreateJournal.ts   Create journal mutation
 │   ├── useUpdateJournal.ts   Update journal mutation + cache invalidation
 │   └── useNotifications.ts   Fetch /notification/my, unread count, mark-read (optimistic)
 │
 ├── store/
 │   └── authStore.ts          Zustand auth store (persisted to localStorage)
 │
 ├── lib/
 │   ├── api.ts                Axios instance + request/response interceptors
 │   ├── queryClient.ts        React Query QueryClient config
 │   └── utils.ts              Utility helpers
 │
 ├── types/
 │   └── index.ts              TypeScript interfaces (User, JournalEntry, etc.)
 │
 ├── constants/
 │   ├── routes.ts             ROUTES constant map
 │   └── emotions.ts           Emotion label → emoji/color mappings
 │
 └── schemas/
     ├── loginSchema.ts        Zod schema for login form
     └── signupSchema.ts       Zod schema for signup form
```

---

### 6.2 State Management

The frontend uses **two layers of state**:

#### Layer 1 — Zustand (`authStore`) for Auth State

```typescript
// store/authStore.ts
{
  user: User | null
  isAuthenticated: boolean
  isLoading: boolean
  _hasHydrated: boolean      // tracks when localStorage has been read
  accessToken: string | null
  refreshToken: string | null
  // actions: setUser, setAccessToken, setRefreshToken, logout, setHasHydrated
}
```

- Uses `persist` middleware with `localStorage` storage under key `brainhealth-auth`.
- `partialize` selectively persists only: `user`, `accessToken`, `refreshToken`, `isAuthenticated`.
- `_hasHydrated` prevents flash of unauthenticated content during SSR hydration.

#### Layer 2 — TanStack Query for Server State

All backend data (journals, profile, moods, etc.) is managed via **React Query**:
- `useQuery` for GET requests (cached, background-refetch).
- `useMutation` for POST/PATCH/DELETE requests (with `onSuccess` cache invalidation).
- `queryClient` is a singleton configured in `lib/queryClient.ts`.
- Wrapped via `QueryClientProvider` in `app/providers.tsx`.

---

### 6.3 Data Fetching Pattern

Each API resource has a dedicated hook file following this pattern:

```typescript
// hooks/useJournals.ts
export const journalKeys = {
  all: ['journals'] as const,
  list: () => [...journalKeys.all, 'list'] as const,
  detail: (id: string) => [...journalKeys.all, 'detail', id] as const,
}

export function useJournals() {
  return useQuery({
    queryKey: journalKeys.list(),
    queryFn: async (): Promise<PaginatedResponse<JournalEntry>> => {
      const response = await api.get<PaginatedResponse<JournalEntry>>('/journal/my')
      return response.data
    },
  })
}
```

**Query key factory pattern** ensures:
- Cache keys are typed and consistent.
- `queryClient.invalidateQueries({ queryKey: journalKeys.list() })` works reliably after mutations.

---

### 6.4 Authentication Flow (Frontend)

#### Email/Password Login

```
User submits form
  → useLogin() calls useMutation
    → POST /auth/signin
      → backend returns { id, name, role, accessToken, refreshToken }
    → onSuccess:
        authStore.setAccessToken(accessToken)
        authStore.setRefreshToken(refreshToken)
        authStore.setUser({ id, name, role, ... })
        router.push(ROUTES.JOURNAL)  // role-based redirect
```

#### Signup Flow

```
User submits signup form
  → useSignup():
    1. POST /auth/signup   (register)
    2. POST /auth/signin   (auto-login)
    → onSuccess: same as login above
```

#### Google OAuth (Frontend Side)

```
User clicks "Login with Google"
  → browser navigates to GET /auth/google/login
    → backend redirects to Google
      → Google callback → backend sends to /callback?accessToken=...&role=...
        → Next.js /callback page reads query params
          → writes to authStore (setUser, setAccessToken, setRefreshToken)
          → router.push(ROUTES.JOURNAL)
```

---

### 6.5 Route Protection (AuthGuard)

The `(dashboard)` route group layout wraps children in `<AuthGuard allowedRoles={['PATIENT', 'THERAPIST', 'ADMIN']}>`:

```typescript
// components/layout/AuthGuard.tsx
export function AuthGuard({ children, allowedRoles }) {
  const { user, isAuthenticated, isLoading, _hasHydrated } = useAuthStore()
  
  useEffect(() => {
    if (!_hasHydrated || isLoading) return  // wait for localStorage to load
    if (!isAuthenticated) router.replace(ROUTES.LOGIN)
    if (allowedRoles && user && !allowedRoles.includes(user.role)) router.replace(ROUTES.HOME)
  }, [isAuthenticated, isLoading, _hasHydrated, user, allowedRoles, router])

  if (!_hasHydrated || isLoading) return <Spinner />  // SSR hydration guard
  if (!isAuthenticated) return null
  return <>{children}</>
}
```

**Key detail:** The `_hasHydrated` flag prevents the guard from redirecting before Zustand has read from `localStorage`. Without this, authenticated users would briefly see a redirect flash on page refresh.

---

### 6.6 Axios API Client & Token Refresh

`lib/api.ts` exports a configured Axios instance:

**Request interceptor:**
- Reads `localStorage.getItem('brainhealth-auth')` → extracts `state.accessToken`.
- Sets `Authorization: Bearer <token>` on every outgoing request.

**Response interceptor (Silent Token Refresh):**
- On `401` response:
  1. If the failing request is `/auth/refresh` or `/auth/signin` → clear storage + redirect to `/login`.
  2. If a refresh is already in progress (`isRefreshing = true`) → queue the request in `failedQueue`.
  3. Otherwise: set `isRefreshing = true`, read refresh token from localStorage, call `POST /auth/refresh`.
  4. On success: update both tokens in localStorage, retry the original request and all queued requests.
  5. On failure: clear localStorage → redirect to `/login?error=session_expired`.

This implements the **failed-queue token refresh pattern** — concurrent 401s don't trigger multiple refresh calls.

---

## 7. Full API Reference

Base URL: `http://localhost:8001`  
Swagger UI: `http://localhost:8001/api/docs`

### Auth
| Method | Path | Auth | Body | Description |
|---|---|---|---|---|
| POST | /auth/signup | None | `{name, email, password}` | Register |
| POST | /auth/signin | None | `{email, password}` | Login |
| POST | /auth/refresh | RefreshToken | `{refresh}` (refresh token in the body) | Rotate tokens |
| POST | /auth/signout | JWT | — | Invalidate refresh token |
| GET | /auth/google/login | None | — | Start Google OAuth |
| GET | /auth/google/callback | None | — | Google OAuth callback |

### User
| Method | Path | Auth | Body | Description |
|---|---|---|---|---|
| GET | /user/profile | JWT | — | Get own profile |
| PATCH | /user/profile | JWT | `{name?, phone?, profileImage?, patientProfile?, therapistProfile?}` | Update profile |
| POST | /user/guardian | JWT+PATIENT | `{guardianEmail, guardianName?, guardianPhone?, relationship?}` | Set guardian |
| GET | /user/patients | JWT+THERAPIST | — | List therapist's patients |
| GET | /user/all | JWT+ADMIN | — | All users |

### Journal
| Method | Path | Auth | Body/Query | Description |
|---|---|---|---|---|
| POST | /journal | JWT | `{title?, content}` | Create journal entry |
| GET | /journal/my | JWT | `?page=&limit=` | Own entries (paginated) |
| GET | /journal/:id | JWT | — | Single entry |
| PATCH | /journal/:id | JWT | `{title?, content?}` | Update entry |
| DELETE | /journal/:id | JWT | — | Delete entry |
| GET | /journal/patient/:patientId | JWT+THERAPIST | `?page=&limit=` | Patient entries |
| PATCH | /journal/:id/comment | JWT+THERAPIST | `{therapistComment}` | Add comment |

### Mood
| Method | Path | Auth | Body/Query | Description |
|---|---|---|---|---|
| POST | /mood | JWT+PATIENT | `{mood: EmotionLabel, intensity: 1-10, note?}` | Log mood |
| GET | /mood/my | JWT | `?from=&to=` | Own logs |
| GET | /mood/insights | JWT | — | 7-day insights |
| GET | /mood/patient/:id | JWT+THERAPIST | — | Patient logs |

### Chatbot
| Method | Path | Auth | Body | Description |
|---|---|---|---|---|
| POST | /chatbot/session | JWT | — | Start session |
| GET | /chatbot/sessions | JWT | — | My sessions |
| GET | /chatbot/session/:id | JWT | — | Session + messages |
| DELETE | /chatbot/session/:id | JWT | — | Delete session |
| POST | /chatbot/message | JWT | `{sessionId, content}` | Send message |

### CBT
| Method | Path | Auth | Body/Query | Description |
|---|---|---|---|---|
| GET | /cbt | JWT | `?category=&difficulty=` | List exercises |
| GET | /cbt/:id | JWT | — | Single exercise |
| POST | /cbt | JWT+ADMIN | `{title, description, category, steps[], duration?, difficulty?}` | Create exercise |
| GET | /cbt/completions/my | JWT | — | My completions |
| POST | /cbt/:id/complete | JWT+PATIENT | `{feedback?, rating?}` | Complete exercise |

### Appointment
| Method | Path | Auth | Body | Description |
|---|---|---|---|---|
| POST | /appointment | JWT+PATIENT | `{therapistId, scheduledAt, duration?, sessionType?, notes?}` | Book appointment |
| GET | /appointment/my | JWT | — | My appointments |
| PATCH | /appointment/:id/confirm | JWT+THERAPIST | — | Confirm |
| PATCH | /appointment/:id/cancel | JWT | — | Cancel |
| PATCH | /appointment/:id/complete | JWT+THERAPIST | `{therapistNotes?, meetingLink?}` | Complete |

### Therapist
| Method | Path | Auth | Body/Query | Description |
|---|---|---|---|---|
| GET | /therapist | None | `?specialization=` | Verified therapists |
| GET | /therapist/:id | None | — | Therapist + reviews |
| POST | /therapist/review/:profileId | JWT+PATIENT | `{rating, comment?}` | Submit review |
| PATCH | /therapist/verify/:userId | JWT+ADMIN | — | Verify therapist |

### Report
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | /report/my | JWT | Own reports |
| GET | /report/all | JWT+ADMIN | All reports |
| GET | /report/patient/:id | JWT+THERAPIST | Patient reports |

### Admin
| Method | Path | Auth | Query | Description |
|---|---|---|---|---|
| GET | /admin/users | JWT+ADMIN | `?role=&isActive=` | All users |
| GET | /admin/dashboard | JWT+ADMIN | — | Platform stats |
| PATCH | /admin/user/:id/deactivate | JWT+ADMIN | — | Deactivate user |
| GET | /admin/crisis | JWT+ADMIN | — | Crisis events |

### Notification
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | /notification/my | JWT | Own notifications |
| PATCH | /notification/:id/read | JWT | Mark read |

---

## 8. Software Design Patterns Used

### Backend

| Pattern | Where | How |
|---|---|---|
| **Module pattern** | All NestJS modules | Each domain (auth, journal, mood, etc.) is encapsulated in its own `@Module()`. Follows NestJS convention. |
| **Dependency Injection (DI)** | Everywhere | NestJS IoC container — services, guards, strategies are injected via constructors. |
| **Repository pattern (via Prisma)** | All services | `PrismaService` acts as the data access layer. Services never write raw SQL. |
| **Strategy pattern** | Auth strategies | `LocalStrategy`, `JwtStrategy`, `RefreshStrategy`, `GoogleStrategy` all extend `PassportStrategy`. Swappable auth mechanisms. |
| **Guard pattern** | `JwtAuthGuard`, `RolesGuard`, `LocalAuthGuard`, etc. | NestJS `CanActivate` guards — middleware-like but aware of DI and execution context. |
| **Decorator pattern** | `@Roles(...)` | Custom metadata decorator using `SetMetadata` — declaratively attaches role requirements to route handlers. |
| **Filter / Exception pattern** | `GlobalExceptionFilter` | `@Catch()` global exception filter — centralizes error formatting. |
| **Factory / Config pattern** | `jwtConfig`, `refreshConfig`, `goggleOauthConfig` | NestJS `registerAs()` config factories — typed, injectable configuration objects. |
| **Observer / Event pattern** | `NotificationService` | Acts as a simple synchronous event bus — other services call `notificationService.createNotification()` as a side effect. |
| **Cron / Scheduler pattern** | `ReportService` | `@Cron('0 0 * * 0')` decorator — weekly scheduled background job using `@nestjs/schedule`. |
| **DTO pattern** | All controllers | `class-validator` decorated DTOs validate and type-shape incoming request bodies. |
| **Transaction script** | `UserService.updateProfile()` | `prisma.$transaction()` ensures profile update + sub-profile upsert are atomic. |
| **Ownership-verified read** | Journal, Chatbot | `findFirst({ where: { id, userId } })` — combines existence check + authorization in one DB query, preventing IDOR. |
| **Graceful degradation** | HuggingFace, Groq | Both external API calls have try/catch with neutral fallbacks — external API failure never crashes the feature. |

### Frontend

| Pattern | Where | How |
|---|---|---|
| **Container/Hook pattern** | All hooks (`useLogin`, `useJournals`, etc.) | Business logic and API calls are extracted into custom hooks, keeping page components clean. |
| **Query key factory** | `journalKeys`, `profileKeys` | Typed query key factories ensure consistent cache keys across queries and mutations. |
| **Interceptor pattern** | `lib/api.ts` | Axios request + response interceptors handle token injection and silent refresh globally. |
| **Failed-queue refresh** | `lib/api.ts` | Concurrent 401s are queued while a single refresh is in flight — classic debounced refresh pattern. |
| **Persist middleware** | `authStore` with Zustand `persist` | Auth state survives page reloads via localStorage, with controlled hydration via `_hasHydrated`. |
| **Route group layout** | `(auth)/`, `(dashboard)/` | Next.js App Router route groups — different layouts without URL segments. |
| **Compound guard** | `AuthGuard` component | Waits for both hydration AND async loading before deciding redirect — prevents false logout flashes. |
| **Schema-driven forms** | `loginSchema.ts`, `signupSchema.ts` | Zod schemas define validation rules, React Hook Form + `@hookform/resolvers/zod` wires them to form state. |
| **Module aliasing** | `@/` path alias | `tsconfig` `paths` maps `@/` → `src/` for clean imports throughout the frontend. |

---

## 9. End-to-End Request Flows

### Flow 1 — Patient Creates a Journal Entry

```
Frontend (useCreateJournal.ts)
  1. User types journal content, submits form
  2. useMutation → api.post('/journal', { title, content })
  3. Axios interceptor reads localStorage → sets Authorization: Bearer <accessToken>

Backend (POST /journal)
  4. JwtAuthGuard: validates access token → extracts { id, name, role }
  5. JournalController.create(req.user.id, dto) → JournalService.create()
  6. JournalService.detectEmotion(content):
     → fetch HuggingFace API
     → returns { emotion: 'sadness', score: 0.91 }
  7. JournalService.checkCrisis(content):
     → scans for crisis keywords
     → returns false
  8. prisma.journalEntry.create({ userId, title, content, detectedEmotion: 'sadness', emotionScore: 0.91, isCrisis: false })
  9. Returns created entry

Frontend (onSuccess)
  10. queryClient.invalidateQueries(journalKeys.list())  → refreshes journal list
  11. router.push(ROUTES.JOURNAL)
```

### Flow 2 — Token Expiry & Silent Refresh

```
Frontend (any API call)
  1. api.get('/journal/my') → Axios sends expired access token
  
Backend
  2. JwtStrategy validates token → expired → throws UnauthorizedException
  3. Returns 401

Frontend (response interceptor)
  4. 401 detected, not a refresh/signin endpoint
  5. isRefreshing = false → set isRefreshing = true
  6. Read refreshToken from localStorage
  7. axios.post('/auth/refresh', { refresh: refreshToken })
  
Backend (POST /auth/refresh)
  8. RefreshAuthGuard: validates refresh token → compares Argon2 hash in DB
  9. AuthService.refreshToken() → generates new { accessToken, refreshToken }
  10. Updates hashedRefreshToken in DB
  11. Returns new token pair

Frontend
  12. Update localStorage Zustand state with new tokens
  13. Retry original request with new access token
  14. processQueue() retries any queued concurrent requests
```

### Flow 3 — Weekly Report Generation (Cron)

```
Every Sunday at 00:00 (server time)
  1. @Cron fires ReportService.generateWeeklyReports()
  2. Query: all PATIENT users with an active GuardianLink
  3. For each patient:
     a. Parallel query: moodLogs, journalEntries, chatSessions, completions, appointments (past 7 days)
     b. Crisis count: journalEntries.filter(isCrisis) + chatMessages with isCrisis=true
     c. Calculate dominantEmotion, averageMoodScore
     d. prisma.weeklyReport.create(...)   → status: GENERATED
     e. sendReportEmail → Nodemailer → Gmail SMTP → guardian inbox
     f. Update report status: SENT
     g. notificationService.createNotification(patientId, 'Weekly Report Sent', ...)
     h. If email fails → log error, continue loop (report stays GENERATED)
```

---

## 10. Environment Variables

### Backend (`.env`)

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (Neon pooled connection URL) |
| `DIRECT_URL` | PostgreSQL direct connection (for migrations) |
| `JWT_SECRET` | Secret for signing access tokens |
| `JWT_EXPIRATION_TIME` | Access token expiry (e.g., `15m`) |
| `JWT_REFRESH_SECRET` | Secret for signing refresh tokens |
| `JWT_REFRESH_EXPIRATION_TIME` | Refresh token expiry (e.g., `7d`) |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `GOOGLE_CALLBACK_URL` | OAuth callback URL (e.g., `http://localhost:8001/auth/google/callback`) |
| `FRONTEND_URL` | Frontend origin for CORS + Google redirect (e.g., `http://localhost:3000`) |
| `GROQ_API_KEY` | Groq API key (chatbot) |
| `GROQ_MODEL` | Optional chat model override (default `openai/gpt-oss-120b`) |
| `HUGGINGFACE_API_KEY` | HuggingFace token (must be allowed to call Inference Providers; see §5.6) |
| `HF_EMOTION_MODEL` / `HF_SENTIMENT_MODEL` / `HF_ZEROSHOT_MODEL` | Optional model-id overrides for text analysis |
| `ML_SERVICE_URL` | Internal ML service base URL (default `http://127.0.0.1:8002`) |
| `ML_SERVICE_KEY` | Shared secret sent as `X-Internal-Key` to the ML service (must match its `ML_SERVICE_KEY`) |
| `MAIL_HOST` | SMTP host (default: `smtp.gmail.com`) |
| `MAIL_PORT` | SMTP port (default: `587`) |
| `MAIL_USER` | Gmail address |
| `MAIL_PASS` | Gmail **app password** (16 characters; a normal Gmail password is rejected) |
| `CRISIS_EMAIL_ALERTS` | Set to `false` to stop emailing therapists on patient crisis flags (default: on) |

### Frontend (`.env.local`)

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | Backend base URL (e.g., `http://localhost:8001`) |

---

## 11. Running the Project

### Backend

```bash
cd backend
npm install
npx prisma generate          # generate Prisma client
npx prisma migrate deploy    # run migrations
npm run dev                  # starts on http://localhost:8001
```

Swagger docs: `http://localhost:8001/api/docs`

### Database note (Neon)

The Neon database contains a table `playing_with_neon` (Neon's sample table, not part of this schema). `npx prisma db push` therefore refuses to run without `--accept-data-loss`, because it wants to drop that table. **Do not pass that flag blindly.** Either drop the sample table yourself first, or apply only the additive changes: `prisma migrate diff --from-schema-datasource prisma/schema.prisma --to-schema-datamodel prisma/schema.prisma --script`, remove the `DROP TABLE "playing_with_neon"` line, then `prisma db execute --schema prisma/schema.prisma --file <script>`. This is how the screening tables were added.

### Known issues and gotchas

- **Invalid AI keys silently degrade features.** `HUGGINGFACE_API_KEY` and the old `CLAUDE_API_KEY` were once unfilled placeholders and the graceful fallbacks hid it (emotion always "neutral"; chat always the canned line). Check the backend log for `Groq chat error` / `HuggingFace API error`.
- **Email credentials are now set and verified.** `MAIL_USER` / `MAIL_PASS` in `.env` hold a real Gmail app password (Google Account > Security > 2-Step Verification > App passwords); a live test email was sent and accepted for delivery, confirming SMTP login works. (Historically these were unfilled placeholders and Gmail rejected the login with `535 BadCredentials`, so no email was ever sent — that is fixed.)
- **The weekly report email now HTML-escapes names.** `patientName`, `guardianName`, the week range and the dominant emotion are escaped via `escapeHtml` (they are user-controlled and were previously interpolated straight into the HTML), and the subject line has line breaks stripped to prevent header injection. Matches the pattern already used by the therapist crisis alert email. Covered by `report.service.spec.ts`.
- **Signup cannot create therapists or guardians.** `CreateUserDto` has no `role`, and `forbidNonWhitelisted` rejects extra fields, so every signup is a PATIENT (the web app's Patient/Therapist selector is not sent). Other roles exist only if set directly in the database.
- **`PATCH /user/profile`** returns only the base user fields (not the sub-profile); read `/user/profile` for those.
- **Nested DTOs need `@ValidateNested()`.** `UpdateProfileDto`'s `patientProfile`/`therapistProfile` lacked it, so nothing inside them was validated: bad dates reached Prisma (500) and unknown fields (e.g. `isVerified`, `userId`) were spread into the database write. Fixed and covered by tests through the real `ValidationPipe`; any new nested DTO must do the same.
- **Journal entries have no minimum length** (content just must be non-empty). Title is limited to 100 characters on update.
- **Dropped:** the earlier issues "therapists are not notified of crises" (now they are, see `CRISIS_ALERT`), "profile date of birth returns 500" and "a one-word crisis journal entry is rejected" are fixed.

### Frontend

```bash
cd brainhealth-frontend
npm install
npm run dev                  # starts on http://localhost:3000
```

---

## Key Security Principles Applied

1. **No raw passwords in DB** — All passwords hashed with Argon2 (memory-hard, resistant to GPU cracking).
2. **Refresh token rotation** — Every refresh generates a new pair; old tokens are invalidated.
3. **Token stored as hash** — The refresh token is stored hashed in DB; even a DB leak doesn't expose raw tokens.
4. **IDOR prevention** — Ownership always verified at DB level with `findFirst({ where: { id, userId } })`.
5. **Whitelist validation** — `ValidationPipe` with `whitelist: true` strips all properties not declared in DTOs.
6. **Role enforcement at two levels** — JWT guard (authentication) must pass before `RolesGuard` (authorization).
7. **No raw errors exposed** — `GlobalExceptionFilter` catches all exceptions; Prisma/DB errors are logged but never surfaced to clients.
8. **Crisis safety net** — Both the chatbot and journal run keyword-based crisis detection independently, triggering notifications regardless of which channel the user uses.
9. **Graceful external API failure** — HuggingFace and Groq failures never crash the endpoint — they fall back silently.
10. **Email failure isolation** — A Nodemailer failure for one patient in the weekly cron does not abort processing for remaining patients.
