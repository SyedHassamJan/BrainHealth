# BrainHealth — Implementation Brief (Mobile App + AI Pipeline)

> **How to use this doc:** Hand this file to Claude Code together with `SYSTEM_DOCUMENTATION.md` (the existing backend/web reference). This doc covers what's *new*: the React Native mobile app, and the free/open-source AI stack for the chatbot and (optional) facial/voice analysis expansion. It does not repeat anything already fully documented in `SYSTEM_DOCUMENTATION.md` — refer there for existing DB schema, RBAC, and API routes.

---

## Part A — Mobile App (React Native)

### A.1 Overview

The mobile app is a second client for the **same NestJS API** (`http://<host>:8001`). No new backend modules are required for feature parity with the web app. Only additions: push notifications and OAuth redirect handling for mobile.

```
┌───────────────────────────┐     ┌───────────────────────────┐
│   Next.js Web App         │     │   React Native App        │
│   (existing)              │     │   (new)                   │
└─────────────┬─────────────┘     └─────────────┬─────────────┘
              │                                  │
              └──────────────┬───────────────────┘
                              │ HTTPS / REST (Bearer JWT)
                              ▼
                  ┌───────────────────────┐
                  │   NestJS API (8001)   │   ← unchanged
                  └───────────┬───────────┘
                              ▼
                  ┌───────────────────────┐
                  │  PostgreSQL (Supabase)│
                  └───────────────────────┘
```

### A.2 Technology Stack

| Layer | Choice | Why |
|---|---|---|
| Framework | **React Native + Expo** (managed workflow) | Fastest path for FYP timeline; no native build tooling |
| Language | **TypeScript** | Same DTO/type patterns as existing frontend |
| Navigation | **React Navigation** (native-stack + bottom-tabs) / Expo Router | Standard, well documented |
| State management | **Zustand** | Same as web — `authStore` logic ports ~1:1 |
| Server state | **TanStack Query (React Query)** | Same query-key-factory pattern as web |
| HTTP client | **Axios** | Same interceptor pattern, storage swapped (see A.4) |
| Secure token storage | **expo-secure-store** | Encrypted — replaces `localStorage` |
| Auth (Google) | **expo-auth-session** + **expo-web-browser** | In-app browser + deep link, no server redirect page |
| Forms | **React Hook Form** + **Zod** | Same as web |
| Push notifications | **expo-notifications** | New capability |
| Styling | **NativeWind** (Tailwind for RN) | Keeps utility-class habits from web Tailwind v4 |
| Icons | **lucide-react-native** | Same icon set as web |

**Left behind (no RN equivalent needed):** GSAP, Lenis, Three.js — web-only presentation concerns. Use `react-native-reanimated` if native motion is wanted.

### A.3 Project Structure

```
brainhealth-mobile/
├── app/                        # Expo Router screens (file-based routing)
│   ├── (auth)/
│   │   ├── signin.tsx
│   │   └── signup.tsx
│   ├── (tabs)/
│   │   ├── journal/
│   │   ├── mood/
│   │   ├── chatbot/
│   │   ├── appointments/
│   │   └── profile/
│   └── callback.tsx            # OAuth deep-link landing screen
├── src/
│   ├── api/
│   │   ├── client.ts            # Axios instance + interceptors
│   │   └── journal.ts, mood.ts, ...
│   ├── hooks/                   # useLogin, useJournals, etc. (ported from web)
│   ├── store/
│   │   └── authStore.ts         # Zustand + SecureStore persist
│   ├── components/
│   └── constants/routes.ts
├── app.json                     # Expo config (scheme, deep link, push)
└── .env
```

### A.4 Authentication

**Email/password** — unchanged contract (`/auth/signin` → `{ accessToken, refreshToken }`). Only storage differs: `expo-secure-store` instead of `localStorage`, wired into the Zustand `persist` middleware via a custom storage adapter.

**Google OAuth — mobile flow (differs from web):**
```
1. App opens in-app browser (expo-web-browser) at:
   {API_URL}/auth/google/login?redirect_uri=brainhealth://callback

2. User completes Google consent in the in-app browser.

3. Existing GoogleStrategy.validate() runs unchanged →
   authService.login() generates tokens.

4. Backend redirects to the app's custom URL scheme instead of
   FRONTEND_URL:
   brainhealth://callback?accessToken=...&refreshToken=...&role=...

5. Expo's deep-link handler routes to app/callback.tsx, which reads
   the params and writes them via authStore — same logic as web's
   /callback page.
```

**Token refresh** — same rotation logic reused as-is. Port the "queue concurrent 401s while one refresh is in flight" interceptor pattern from web `lib/api.ts`, swapping `localStorage` calls for `SecureStore.getItemAsync`/`setItemAsync`.

### A.5 API Integration

No new endpoints needed for feature parity — reuse every route in `SYSTEM_DOCUMENTATION.md` §7 (`/journal`, `/mood`, `/chatbot`, `/appointment`, `/therapist`, `/cbt`, `/report`, `/user`, `/admin`).

New endpoint needed for push (see A.6):
```
POST /user/push-token   → JWT-protected
  body: { expoPushToken: string }
  → stores token on the User row (new column: expoPushToken?)
```

### A.6 Push Notifications (new capability)

```
1. On login, app requests push permission (expo-notifications).
2. App registers a push token, POSTs it to /user/push-token.
3. Everywhere the backend currently calls
   notificationService.createNotification(...) (appointment confirm,
   weekly report sent, crisis detected), also POST an Expo push
   message to https://exp.host/--/api/v2/push/send using that
   user's stored token. No extra infra needed.
4. Missing/invalid token → fail silently (same graceful-degradation
   pattern already used for HuggingFace/Claude calls).
```

### A.7 Offline & Error Handling

- TanStack Query cache gives "last known data" offline for free.
- Wrap mutations (create journal, log mood, book appointment) with a network check; a clear "couldn't save, try again" toast is sufficient for FYP scope — full offline write-queueing is not required.
- Crisis-detection endpoints (`/journal`, `/chatbot`) must never fail silently to the user, given the safety-critical nature of crisis flagging.

### A.8 Environment Variables

| Variable | Description |
|---|---|
| `EXPO_PUBLIC_API_URL` | Backend base URL (use LAN IP, not `localhost`, for physical-device testing) |
| `EXPO_PUBLIC_GOOGLE_REDIRECT_SCHEME` | `brainhealth://callback` |

### A.9 Running

```bash
cd brainhealth-mobile
npm install
npx expo start
# scan QR with Expo Go, or press 'a' / 'i' for emulator
```

### A.10 Backend Changes Required (small, additive only)

| Change | Size | Reason |
|---|---|---|
| Configurable OAuth redirect target (allow-list `redirect_uri`) | Few lines in `AuthController`/`GoogleStrategy` | Mobile can't use a browser-page redirect |
| `expoPushToken` column on `User` + `/user/push-token` endpoint | Small | Enables real push |
| Send Expo push alongside existing `notificationService.createNotification()` calls | Small, additive | Reuses existing trigger points |

Everything else (auth, RBAC, journaling, mood, chatbot, appointments, CBT, reports) is consumed unmodified.

---

## Part B — AI Model Stack (Free/Open-Source Options)

### B.1 Chatbot — alternatives to Claude Haiku

The current `ChatbotModule` calls Anthropic's Claude Haiku via API key. Free swap-in options (all OpenAI-compatible or simple REST, minimal code change to `ChatbotService`):

| Option | Notes |
|---|---|
| **Groq (recommended)** | Free tier: rate-limited (~30 req/min, capped daily tokens), no card required. Models: Llama 3.3 70B, Llama 4 Scout/Maverick, GPT-OSS-20B/120B, Qwen3 32B. OpenAI-compatible API — very fast (500–1000 tok/s), good for live demos. |
| **Google Gemini API** | Gemini 2.5/3 Flash-Lite has a genuinely free, non-expiring developer tier (rate-limited). Backup option; needs a Google Cloud project. |
| **HuggingFace Inference API** | Already integrated (used for emotion detection) — could route chat through a free hosted instruction model too, but weaker conversational quality/latency than Groq. |

**Recommendation for FYP:** Groq + Llama 3.3 70B — free, fast, near drop-in replacement since the existing Claude call is already a simple API call in `ChatbotService`.

### B.2 Facial / Voice Analysis Pipeline (if expanding scope)

All free/open-source, no paid APIs required:

| Component | Tool | License |
|---|---|---|
| Face landmarks/mesh | **MediaPipe** (Google) | Free, open source, runs locally/server-side |
| General CV utilities | **OpenCV** | Free, open source |
| Face/emotion recognition models | **DeepFace** (wraps VGG-Face, Facenet, ArcFace) | Free, open source Python library |
| Speech-to-text | **OpenAI Whisper** (self-hosted) or Google Speech-to-Text (free tier) | Free (Whisper) / rate-limited free tier (Google) |

**Datasets** (for training, if you build your own model rather than using pretrained DeepFace models): FER2013, RAF-DB, CK+, JAFFE, RAVDESS, CREMA-D, TESS, SAVEE — all free/academic-use. **Exception:** AffectNet requires a signed academic-license request (free, but not instant) — apply early if using it.

Compute: no paid API needed, but training/inference benefits from GPU access — Google Colab's free tier is sufficient for small-scale FYP-level training/experimentation.

### B.3 Where Inference Runs — Architecture Pattern

Matches the existing HuggingFace/Claude pattern already in the codebase: client (web or mobile) sends raw input to a NestJS endpoint; the **backend** performs inference and returns a small JSON result. The client never talks to any ML runtime directly, and no inference happens on-device.

```
Client (web/mobile)
  → POST /journal or /chatbot or /analyze-face (raw text/image/audio)
       ↓
NestJS API (existing)
  → calls out to:
       - HuggingFace API (emotion detection) — existing
       - Groq/Gemini API (chatbot) — existing pattern, new provider
       - Python microservice (FastAPI) — NEW, for MediaPipe/OpenCV/
         DeepFace/custom fusion model, if facial/voice scope is added
       ↓
Returns result → client renders it
```

**Why a separate Python microservice for face/voice:** NestJS (Node) doesn't run these Python ML libraries directly. Stand up a small FastAPI service (e.g. `POST /analyze-face`, `POST /analyze-voice`) that loads the models once at startup and exposes simple REST endpoints. NestJS calls it internally over HTTP, exactly like it currently calls the HuggingFace REST API — no new pattern to learn, just one more internal service.

**Why not on-device:** mobile CPUs struggle with these models, it drains battery/heat, and it's inconsistent with the rest of the architecture (which already centralizes all AI calls server-side). Keeping inference server-side also makes the system easier to demo and defend to a committee.

---

## Part C — Suggested Task Order for Claude Code

1. Scaffold the Expo RN project structure (Part A.3).
2. Port `authStore`, Axios client + interceptors, and existing web hooks (`useLogin`, `useJournals`, etc.) to RN, swapping storage layer to `expo-secure-store`.
3. Implement Google OAuth deep-link flow (A.4) + make the small backend redirect-URI change (A.10).
4. Wire up core screens against existing API routes (journal, mood, chatbot, appointments, CBT, profile) — no backend changes needed here.
5. Add push notification support (A.6): `expoPushToken` column, `/user/push-token` endpoint, Expo push calls alongside existing notification triggers.
6. (Optional, if scope expands) Swap Claude Haiku → Groq in `ChatbotService` (Part B.1).
7. (Optional, if scope expands) Stand up the FastAPI microservice for facial/voice analysis (Part B.2–B.3), wire a new NestJS module to call it.
