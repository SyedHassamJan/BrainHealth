# BrainHealth — Session Handoff (saved 2026-10-05)

> Paste this file (or point Claude at it) at the start of a new session so no progress is lost.
> Read alongside `CLAUDE.md`, `SYSTEM_DOCUMENTATION.md`, `FUSION_METHODOLOGY.md`, `MULTIMODAL_SCREENING_BRIEF.md`, `IMPLEMENTATION_BRIEF.md`.
> Nothing from this session has been committed or pushed. Do not push unless asked.

## 1. Where the project stands

| Area | State |
|---|---|
| Backend (NestJS, :8001) | Complete for current scope. Questionnaires, screening, fusion layer, history, crisis alerts all built and tested. |
| ML service (FastAPI, :8002) | Complete: face (DeepFace + MediaPipe), voice (Whisper), healthy. |
| Web frontend (Next.js, :3000) | Built. `BrainHealth_Frontend_Phase1_Prompt.md` is an OLD spec (assumes Firebase auth) — superseded, do not follow it. |
| Mobile app (Expo SDK 57, patient-only) | Phase 1 built and under phone review. Screening screens (questionnaires, camera, voice, results, progress) exist. |
| Fusion layer | Rule-based risk indicator, NOT a trained model. Never call it "prediction" or "diagnosis". |

## 2. Done this session

1. **Questionnaire bug fixed.** Cause: the Screening tab pushed `/screening/questionnaire/index`, which on a real device matched the `[type]` route with `type = "index"`, so the app requested `/questionnaire/index` and the backend's `ParseEnumPipe` replied "Validation failed (enum string is expected)". Fix: `brainhealth-mobile/src/app/(patient)/(tabs)/screening.tsx` now pushes `/screening/questionnaire`. Verified by tsc, 8 navigation tests, and live backend test (all 4 instruments + crisis flag). **Not yet confirmed on the phone; user said "I think fixed".**
2. **Breathing space + ambient backgrounds (Phase 1 + part of Phase 2):**
   - `src/app/(patient)/breathe.tsx` — rhythm chooser (Gentle 4/6, Steady 4-4-4-4, Deep rest 4-7-8), length (1/3/5 min or open-ended), animated orb, soft haptics (toggle), no visible countdown, "I'm done for now" always visible, gentle completion message.
   - `src/components/ui/AmbientBackground.tsx` — muted looping video with soft wash; pauses off-screen/backgrounded; still gradient under reduce-motion; drifting-gradient fallback when no clip.
   - `src/constants/ambient.ts` — clip registry (`water`, `rain`, `lake`), all currently `null`.
   - `src/lib/breathing.ts` + `src/lib/__tests__/breathing.test.ts` — pure logic and tests.
   - `src/components/home/BreathePrompt.tsx` — Home card now tappable, opens `/breathe`.
   - `src/app/(patient)/_layout.tsx` — slow 600 ms fade for the breathe screen.
   - `expo-video ~57.0.5` installed (config plugin added to app.json).
   - Verification: `tsc --noEmit` clean; full jest = 46 passed, 27 skipped (live suites skipped without `LIVE_API_URL`); Metro bundled without errors. **Not yet seen on a phone.**
3. Throwaway live-test user was created in the dev DB (email starts `smoketest-mobile+`). Delete with `brainhealth-mobile/test/live/cleanup.js`.

## 3. Pending / next steps (in priority order)

1. **Phone review** (reload Expo Go): questionnaires chooser opens and all 4 submit; breathing screen (Home → "Take a moment" card); voice transcript + step trackers; camera step tracker + "no face" message + permission denied message; Results "Inputs" summary; Progress screen.
2. **DECISION CHANGE (2026-10-05): no background videos.** The user chose an attractive code-drawn UI instead. `AmbientBackground.tsx` now renders a gradient + drifting glows + a per-scene animation (water = ripples, rain = slow droplets, lake = drifting mist) in Reanimated; palettes in `src/constants/ambient.ts` (`AMBIENT_PALETTES`; `AMBIENT_CLIPS` removed). tsc clean, jest 46 pass. NOT yet seen on a phone. `expo-video` is still installed and in app.json plugins but now unused (can be removed). The Higgsfield notes below are obsolete.
   ~~Generate 3 background clips with Higgsfield MCP~~ — was BLOCKED ON CREDITS (updated 2026-10-05): the connector is now authorized and its tools load (`generate_video`, `generate_video_batch`, `jobs_wait`, `balance`, `models_explore`). But the account is on the **free plan with 10 credits**, and one 8 s clip on `seedance_2_5` (9:16) costs **56 credits** (~170 for all three). Nothing was generated or spent. Options: (a) top up/upgrade Higgsfield then ask Claude to generate all three; (b) preflight cheaper models/shorter durations with `get_cost: true` and check for a free-trial unlim allowance (`models_explore` with `unlim: true`); (c) use free stock loops (Pexels/Pixabay: "rain on window", "water droplets", "misty lake") and drop them into `brainhealth-mobile/assets/video/`. Note: video aspect should suit a portrait phone screen; verify loop seamlessness and strip audio.
   - Clips chosen by user (skip the pastel hallway): **water drips**, **rain on glass**, **calm lake/mist**.
   - Prompts: water — "Macro slow-motion water droplets falling into still water, gentle ripples, soft sage and misty blue tones, shallow depth of field, calm, no people."; rain — "Rain streaming slowly down a window at dusk, blurred warm lights beyond, cosy and quiet."; lake — "Still lake at dawn with drifting mist, muted blue and green, almost no movement."
   - Requirements: seamless loops, 8–12 s, muted, desaturated, 720p, ~1–3 MB each, no audio.
   - Wire-in: add files to `assets/video/`, then replace the `null` in `src/constants/ambient.ts` with `require('../../assets/video/<file>.mp4')`. **Do not add a `require` before the file exists — Metro fails the whole bundle.**
   - Use videos only on rest spaces (breathing first, then Home / Chat start / Sign-in). Keep forms/results on plain canvas.
3. **HELD until the user has seen the above on the phone:** Phase 3 (screen transitions, press feedback, one-question-per-screen questionnaire with auto-save, slow-fill result bars, skeleton loaders) and Phase 4 (copy audit for no-shame tone, "growth map" progress view with cumulative milestones and no streaks, soften crisis colour to muted berry/terracotta, opt-in gentle notifications). Remaining Phase 2 ideas: persistent always-reachable "I need support" button, low-energy mode, optional ambient sound (`expo-audio` already installed).
4. **Optional, not approved:** `expo-keep-awake` so the phone doesn't dim during breathing.
5. **Dataset evaluation scripts (item 15)** — user said these are a separate task handled elsewhere. Plan if needed: FER2013 (`fer2013.csv`, Kaggle), GoEmotions (HuggingFace), RAVDESS audio-only speech zip (zenodo, ~230 MB, NOT the 24 GB A/V bundle) into `D:\datasets\`; scripts in `brainhealth-ml-service/scripts/` taking `--data-dir`, never wired into the app. Also a fusion-weight sensitivity analysis (promised in `FUSION_METHODOLOGY.md` §1).
6. **Docs:** `CLAUDE.md` is stale (says screening mobile screens are blocked / item 13). Update it. `SYSTEM_DOCUMENTATION.md` has uncommitted edits from before this session.
7. **Deferred, build only when asked:** mobile Phase 2 Google sign-in (needs https URL), Phase 3 push notifications (needs dev build), guardian viewing screen (blocked on email verification). Therapist/guardian/admin mobile UI is deliberately NOT to be built. Crisis alert emails need real `MAIL_USER` / `MAIL_PASS`.
8. FYP report write-up: results tables, limitations (see `FUSION_METHODOLOGY.md` §9), screenshots, untested cases (turned-head photos, phone-mic audio, non-English speech).

## 4. Design direction (from the user + the Gapsy case study)

The app is for people who may be mentally unwell: it must feel safe and reduce stress, with gentle animation.
- Colours: muted blues, sage greens, soft earth tones; no bright red/orange; crisis states in muted berry/terracotta, not alarm red.
- Motion: slow, soft, never flashing; honour reduce-motion; soft haptics.
- Copy: never shaming ("We're here whenever you need" not "you missed your goal"). No streaks; use cumulative progress.
- Simplicity: one clear next step, auto-save, always a safe exit, no timers/pressure.
- Crisis: help always reachable; never gate safety features.
- Already in the app: calm sage/lavender/peach palette (light + dark), Fraunces + Nunito fonts, `Reveal`/`Fade` entrance animations (`src/components/ui/motion.tsx`), pressed-card/button easing, `BreathingOrb`, floating tab bar.

## 5. How to run everything (Windows / PowerShell)

Backend (:8001) — if it fails with `PrismaClientInitializationError` / `P1001` it is just Neon waking up; Ctrl+C and rerun:
```
cd D:\CodeBaseLEGACY\FYP\backend
npm run dev
```
ML service (:8002). `ML_SERVICE_KEY` must match the backend's `.env` value (look it up there; it is intentionally not copied into this file):
```
cd D:\CodeBaseLEGACY\FYP\brainhealth-ml-service
$env:ML_SERVICE_KEY = "<value from backend .env>"
$env:WHISPER_CACHE_DIR = "D:\whisper_models"
$env:WHISPER_MODEL = "base"
$env:PYTHONUTF8 = "1"
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8002
curl http://127.0.0.1:8002/health
```
Mobile / Metro (:8081). In Expo Go choose "Enter URL manually": `exp://192.168.100.20:8081` (same Wi-Fi as the PC):
```
cd D:\CodeBaseLEGACY\FYP\brainhealth-mobile
npx expo start --clear
```
If the PC's LAN IP changes (`ipconfig`), update `EXPO_PUBLIC_API_URL` in `brainhealth-mobile\.env` (currently `http://192.168.100.20:8001`) before starting Metro.

Tests:
```
cd brainhealth-mobile
npx tsc --noEmit
npx jest                      # unit tests (live suites skipped)
$env:LIVE_API_URL="http://localhost:8001"; npx jest test/live   # live contract tests (creates a throwaway user)
```

## 6. Known gotchas

- "Cannot connect to Expo CLI" warning in Expo Go = the phone lost Metro (sleep, different Wi-Fi, or Windows Firewall blocking Node on Private networks). Test `http://192.168.100.20:8081/status` in the phone browser; it should say `packager-status:running`.
- The test harness resolves routes differently from a real device; the navigation test did not catch the `/questionnaire/index` bug. Prefer real-device checks for routing.
- Never describe the fusion layer as a "prediction model" or "diagnosis" — always "risk indicator / screening result".
