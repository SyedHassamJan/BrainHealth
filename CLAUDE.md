# BrainHealth — AI Coding Context

## ⚠️ READ THIS FIRST

This monorepo contains separate projects:

| Folder | What it is | Port |
|---|---|---|
| `backend/` | NestJS REST API | 8001 |
| `brainhealth-frontend/` | Next.js App Router frontend | 3000 |
| `brainhealth-ml-service/` | Python FastAPI service, pretrained-model inference only (internal; called by NestJS, never by clients) | 8002 |

## 🚧 Build status (verified 2026-09-26)

- **Mobile app NOT built.** There is no `brainhealth-mobile/` folder anywhere on disk. `IMPLEMENTATION_BRIEF.md` Part C items 1–5 are all still open: Expo scaffold, authStore/Axios/hooks port, Google OAuth deep-link (incl. the backend `redirect_uri` allow-list), core screens, and push notifications (incl. the backend `expoPushToken` column + `POST /user/push-token`). None of that exists in `backend/` either. Do not assume any mobile work is done.
- Multimodal screening (`MULTIMODAL_SCREENING_BRIEF.md` Part F): item 8 (questionnaire module) and item 9 (`/analyze-face` in `brainhealth-ml-service/`) are done. Items 10–12 (voice, text analysis, fusion) are next; item 13 (mobile screening screens) is blocked until the mobile foundation exists.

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
