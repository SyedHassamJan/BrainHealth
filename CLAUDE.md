# BrainHealth — AI Coding Context

## ⚠️ READ THIS FIRST

This monorepo contains separate projects:

| Folder | What it is | Port |
|---|---|---|
| `backend/` | NestJS REST API | 8001 |
| `brainhealth-frontend/` | Next.js App Router frontend | 3000 |
| `brainhealth-mobile/` | React Native (Expo SDK 57) app, own repo (Phase 1 built; see its README) | Metro 8081 |
| `brainhealth-ml-service/` | Python FastAPI service, pretrained-model inference only (internal; called by NestJS, never by clients) | 8002 |

## 🚧 Build status (verified 2026-09-26)

- **Mobile app: Phase 1 (patient-only) built, not yet reviewed on a device.** `brainhealth-mobile/` (Expo SDK 57, NativeWind v5 RC) has the foundation, design system, sign-in/up and the full **patient** app (Home with mood check-in, Journal, Chat, Care = sessions/therapists/CBT, Profile incl. optional guardian link, notifications). It is **patient-only by decision**: therapist/guardian/admin accounts are declined at sign-in and pointed to the website; no therapist or guardian mobile UI is to be built until the user says so. Verified by unit tests, a live contract test against the real backend and a full Metro bundle; the look/feel awaits the user's phone review. **Still to build (when asked):** Phase 2 Google sign-in (code exchange; needs an https URL to verify), Phase 3 push notifications (needs a dev build to verify on Android). A guardian *viewing* screen is blocked on email verification. `IMPLEMENTATION_BRIEF.md` Part C items 1, 2, 4 are done for patients; 3 and 5 are not.
- **Therapist onboarding (2026-10-08):** signup now sends the chosen role (it was silently ignored before, so everyone became a PATIENT). A therapist uploads a CV + photo + profile + WhatsApp number on the web (`/therapist/application`); an admin reviews on `/admin/therapists` and approves/rejects. Only approved therapists are public. Files are stored in the DB (`TherapistDocument`). Mobile Care shows the photo and a "Chat on WhatsApp" button (`wa.me`). Fake-email check on signup/guardian (no MX, adult/throwaway domains). Mood check-in notes now go through the crisis check, and the keyword list covers harm to others and common misspellings.
- **Sharing, dashboard, tour (2026-10-09):** patients choose to share records with a therapist from the mobile therapist profile (`PUT /therapist/:id/share`); a WhatsApp tap only lists them as "contacted" (no access). Therapists see patients and records on the web at `/therapist/patients`. The record endpoints (journal, mood, reports, journal comment) now enforce the link; they previously did not. Mobile check-in shows what was logged plus the note's tone. A first-run guided tour (`src/tour/`) walks new patients through every tab, waiting for a real first check-in and journal entry; finished state is stored on the account (`onboardingCompletedAt`) and it can be replayed from Profile. Hugging Face returned 402 (free credits used up) on 2026-10-09, so emotion detection was unavailable at that time.
- **Therapist alerts:** when a patient triggers a crisis flag, linked therapists get a `CRISIS_ALERT` notification; they see it on the web app's `/notifications` page (unread badge in the navbar; therapists land there after sign-in) and are also emailed (needs real `MAIL_USER`/`MAIL_PASS`; see SYSTEM_DOCUMENTATION known issues).
- Multimodal screening (`MULTIMODAL_SCREENING_BRIEF.md` Part F): items 8–12 are done and tested — questionnaires (8), face analysis (9), voice/Whisper (10), text analysis + voice proxy (11), and the rule-based fusion layer with `RiskAssessment`, face proxy and history endpoints (12). Item 13 (mobile screening screens) is **blocked until the mobile foundation exists**; item 14's backend query already exists (`GET /screening/history`); item 15 (dataset-evaluation scripts for the FYP report) is not started. Methodology and limitations: `FUSION_METHODOLOGY.md`.
- The fusion layer is **rule-based, not a trained model**; never describe it as a "prediction model" or "diagnosis" — it is a *risk indicator / screening result*.

## 📄 Full System Documentation

**Before writing any code, read:**

```
/SYSTEM_DOCUMENTATION.md   ← at this repo root
```

That file contains:
- The complete tech stack for both projects
- The full Prisma DB schema (all 12 models, 5 enums, all relations)
- The complete RBAC model (4 roles + permission matrix)
- Every existing API endpoint (method, path, guard, body)
- Authentication system (4 Passport strategies, JWT + refresh token rotation)
- Frontend architecture (Zustand auth store, React Query patterns, Axios interceptors)
- All software design patterns in use
- Environment variables for both projects

**Do not invent endpoints, models, or patterns that contradict SYSTEM_DOCUMENTATION.md.**
If you need to add something new, follow the established patterns documented there.

## Quick Reference

- Backend runs on `http://localhost:8001`, Swagger at `/api/docs`
- Frontend runs on `http://localhost:3000`
- DB is PostgreSQL via Neon; ORM is Prisma (`backend/prisma/schema.prisma`)
- Passwords hashed with Argon2; JWTs signed with separate access/refresh secrets
- All protected routes require `JwtAuthGuard`; role restrictions add `RolesGuard` + `@Roles()`
