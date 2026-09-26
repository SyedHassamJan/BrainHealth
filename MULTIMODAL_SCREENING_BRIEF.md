# BrainHealth — Multimodal Screening Pipeline (Implementation Brief)

> **How to use this doc:** Hand this file to Claude Code together with `SYSTEM_DOCUMENTATION.md` (existing backend/web reference) and `IMPLEMENTATION_BRIEF.md` (mobile app reference — Part B.2/B.3 of that doc already sketches the microservice pattern this brief fully specifies). This doc covers the new multimodal mental-health screening feature: facial analysis, voice analysis, text analysis, clinical questionnaires, and a rule-based fusion layer that combines them into a risk indicator.

> **Scope note, read first:** Every model used here is **pretrained** — nothing in this feature is trained or fine-tuned from scratch. Datasets (FER2013, RAVDESS, GoEmotions, etc.) are used only to *test and demonstrate* that the pretrained models work correctly (e.g. "does DeepFace correctly classify this labeled image?") — they are never used to train or fine-tune anything. The "AI Prediction Model" concept is implemented as a **rule-based fusion/scoring layer**, not a trained classifier. This distinction must be preserved in code, naming, and any generated documentation — do not describe this as a "trained model" or "prediction model" anywhere.

---

## Part A — New Capability Overview

This feature adds four input modes, a scoring layer, and a follow-up comparison view, on top of the existing journaling/mood/chatbot features (unchanged).

```
User (mobile app)
  │
  ├── Camera capture ──────────► Facial analysis
  ├── Voice recording ─────────► Speech-to-text ──► Text analysis
  ├── Typed text ───────────────────────────────►   Text analysis
  └── Questionnaire (PHQ-9/GAD-7/etc.) ─────────► Score calculation
                                                        │
                                                        ▼
                                            Fusion / Scoring Layer
                                                        │
                                                        ▼
                                        Risk Indicator + Recommendations
                                                        │
                                                        ▼
                                         Stored + compared over time
```

Each input mode is optional and independent — a user can complete just the questionnaire, or just voice, or all four. The fusion layer combines whichever modes are present.

---

## Part B — New Backend Components

### B.1 Questionnaire Module (no AI — pure backend feature)

New NestJS module: `QuestionnaireModule` — `/questionnaire`

| Questionnaire | Measures | Scoring |
|---|---|---|
| PHQ-9 | Depression | Sum of 9 items (0–3 each), standard clinical cutoffs |
| GAD-7 | Anxiety | Sum of 7 items (0–3 each), standard clinical cutoffs |
| OCI-R | OCD | Standard OCI-R scoring |
| DASS-21 | Depression, Anxiety, Stress (combined) | Standard DASS-21 scoring, ×2 multiplier per subscale |

These are fixed, standardized instruments — question text and scoring formulas are public/clinical-domain, not something to invent. Implement scoring exactly per each instrument's official guidelines (cite the source in code comments).

**Schema addition (Prisma):**
```prisma
model QuestionnaireResponse {
  id            String   @id @default(uuid())
  userId        String
  user          User     @relation(fields: [userId], references: [id])
  type          QuestionnaireType   // PHQ9, GAD7, OCIR, DASS21
  answers       Json               // raw per-item answers
  score         Int                // computed total
  severityLabel String             // e.g. "Moderate", per instrument's official bands
  createdAt     DateTime @default(now())
}

enum QuestionnaireType {
  PHQ9
  GAD7
  OCIR
  DASS21
}
```

**Endpoints:**
```
POST /questionnaire/:type/submit   → JWT, PATIENT
  body: { answers: number[] }
  → validates answer count/range per type, computes score + severity label, stores, returns result

GET  /questionnaire/history        → JWT, PATIENT
  → all past submissions, for the follow-up comparison view (Part D)

GET  /questionnaire/history/:userId → JWT, THERAPIST (their patients only, ownership-verified same pattern as journal/mood)
```

### B.2 Facial Analysis Microservice (FastAPI, pretrained inference only)

New service: `brainhealth-ml-service/` (separate from the NestJS API, per the existing pattern in `IMPLEMENTATION_BRIEF.md` §B.3)

```
POST /analyze-face
  body: { image: base64 string }
  → loads MediaPipe Face Mesh + DeepFace (pretrained) at startup, once
  → returns: {
      emotion: string,        // DeepFace's dominant emotion label
      emotionScores: {...},   // per-emotion confidence
      eyeContact: boolean,    // derived from Face Mesh landmarks
      blinkRate: number,      // optional, if computed from a short capture
      headPose: {...}         // yaw/pitch/roll from Face Mesh
    }
  → on failure (no face detected, bad image): return { error: "no_face_detected" }, never crash
```

**Testing/demo use of datasets (not training):** a one-off script (`scripts/evaluate_facial_model.py`) that runs FER2013 sample images through this endpoint and reports accuracy against FER2013's existing labels. This script is for your FYP report/demo only — it is never called by the running app, and must not write anything back into the model.

### B.3 Voice Analysis Microservice (same FastAPI service)

```
POST /analyze-voice
  body: { audio: base64 string }
  → Whisper (pretrained, self-hosted) transcribes audio → text
  → returns: {
      transcript: string,
      duration: number,
      (optional) speakingRate: number,
      (optional) pauseCount: number
    }
  → transcript is then passed to the existing text-analysis path (B.4) — do not duplicate emotion logic here
```

### B.4 Text Analysis — extend existing pattern, add pretrained model

Current `JournalService`/`ChatbotService` already call HuggingFace for emotion detection. Add a **second** pretrained model call (RoBERTa or DistilBERT, whichever HuggingFace Inference API model performs best in your `evaluate_text_model.py` comparison script — see B.5) for the specific signals `Yes.docx` calls for:

```
Input: any text (typed, or Whisper transcript)
  → HuggingFace Inference API, pretrained model, e.g.
    "j-hartmann/emotion-english-distilroberta-base" (existing) for base emotion
    + a second pretrained sentiment/mental-health-language model for
      depression/anxiety/stress-indicative language signals
  → returns: { sentiment, emotionalTone, depressionLanguageScore, anxietyLanguageScore, stressLanguageScore }
```

**Testing/demo use of datasets:** `scripts/evaluate_text_model.py` — runs GoEmotions (or similar labeled text dataset) through candidate pretrained models, reports accuracy, used to justify model choice in your FYP report. Not called by the running app.

### B.5 Fusion / Scoring Layer (rule-based, NOT a trained model)

New service function, e.g. `FusionService.computeRiskIndicator()`, in the NestJS API (pulls together outputs already computed by B.1–B.4, no new external calls):

```typescript
computeRiskIndicator(inputs: {
  facial?: FacialResult,
  voice?: VoiceResult,
  text?: TextResult,
  questionnaires?: QuestionnaireResponse[],
}): RiskIndicator {
  // Weighted rule-based combination, e.g.:
  // - questionnaire severity bands carry the most weight (they're clinically validated instruments)
  // - facial/text emotion signals contribute a smaller adjustment
  // - missing inputs simply don't contribute (no penalty for incomplete data)
  // Document your exact weighting scheme in code comments + your FYP report,
  // citing the clinical screening literature that supports combining
  // self-report + behavioral signals (this is a common technique in
  // multimodal mental health screening research — cite sources in your writeup).
}
```

**Output shape:**
```typescript
{
  depressionRisk: number,   // 0-100, derived mainly from PHQ-9/DASS-21 + text/facial adjustment
  anxietyRisk: number,      // 0-100, derived mainly from GAD-7/DASS-21 + text/facial adjustment
  ocdRisk?: number,         // if OCI-R submitted
  computedAt: Date,
  inputsUsed: string[],     // which modes contributed, for transparency
}
```

Store this as a new `RiskAssessment` row (Prisma model, similar shape to `WeeklyReport`) so history/comparison (Part D) works.

**Framing requirement:** every place this is surfaced in the UI or API response must be labeled "risk indicator" or "screening result" — never "diagnosis" or "prediction," matching the disclaimer language already implied by `Yes.docx` ("this is a risk prediction, not a medical diagnosis").

---

## Part C — Mobile App Integration (React Native)

Per your stated vision, these input modes live in the **mobile app** (per `IMPLEMENTATION_BRIEF.md`'s existing structure).

New screens under `app/(tabs)/screening/` (or similar — adapt to whatever role-aware navigation Claude Code already proposed for the base mobile app):

| Screen | What it does |
|---|---|
| `screening/index.tsx` | Entry point — shows the 4 input options, lets user pick any/all |
| `screening/camera.tsx` | Uses `expo-camera`, captures a frame, POSTs to `/analyze-face` (proxied through NestJS, which calls the FastAPI service internally — mobile never talks to the FastAPI service directly) |
| `screening/voice.tsx` | Uses `expo-av` to record, POSTs audio to `/analyze-voice` |
| `screening/questionnaire/[type].tsx` | Renders PHQ-9/GAD-7/OCI-R/DASS-21 forms, POSTs to `/questionnaire/:type/submit` |
| `screening/results.tsx` | Shows the fused risk indicator + recommendations |

**Camera/mic permissions:** request via `expo-camera`/`expo-av` permission APIs, same pattern as push-notification permission request already planned in `IMPLEMENTATION_BRIEF.md` §A.6 — fail gracefully (show a "camera access needed" message) rather than crashing if denied.

**Routing through NestJS, not direct-to-FastAPI:** the mobile app should call `POST /screening/analyze-face` and `/screening/analyze-voice` on the existing NestJS API (JWT-protected, like every other endpoint), and NestJS internally forwards to the FastAPI microservice — exactly the same pattern as the existing HuggingFace call. This keeps auth, rate-limiting, and error-handling consistent with the rest of the app, and means the FastAPI service is never exposed to the internet directly.

---

## Part D — Follow-Up / Progress Comparison

New screen: `app/(tabs)/screening/progress.tsx`

```
GET /screening/history   → JWT, PATIENT
  → returns all past RiskAssessment rows, sorted by date
  → mobile renders a simple line chart (risk % over time per category)
```

Matches the "Week 1: 82% → Week 3: 45%" comparison described in `Yes.docx` — this is just a query + chart over already-stored `RiskAssessment` rows, no new AI involved.

---

## Part E — What NOT to build

- No custom model training pipeline, no training loop, no model checkpoints saved by your app.
- No claim anywhere (code comments, UI text, API response fields) that this is a "trained model," "diagnosis," or "prediction" in the clinical sense — always "risk indicator" / "screening result."
- Dataset evaluation scripts (B.2, B.4) are standalone, one-off scripts for your FYP report — they are not part of the running application and Claude Code should not wire them into any request path.

---

## Part F — Suggested Task Order (append to existing Part C task order in `IMPLEMENTATION_BRIEF.md`)

8. Questionnaire module: schema, scoring logic per instrument, endpoints (B.1) — pure backend, no ML, do this first since it's the simplest and most clinically grounded piece.
9. Stand up the FastAPI microservice with `/analyze-face` (MediaPipe + DeepFace) — test with a few manual images before wiring into the app.
10. Add `/analyze-voice` (Whisper) to the same FastAPI service.
11. Extend text analysis (B.4) with the second pretrained model for depression/anxiety-language signals.
12. Build the fusion/scoring layer (B.5) in NestJS — this depends on 8–11 all returning real data first.
13. Mobile screens (Part C) — camera, voice, questionnaire forms, results view.
14. Progress/comparison view (Part D).
15. (For your FYP report only, not part of the app) Write the dataset-evaluation scripts (B.2, B.4) to benchmark your chosen pretrained models against FER2013/GoEmotions/etc.

Build and confirm each numbered step before moving to the next, same as the existing mobile-app build process.
