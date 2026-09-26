# BrainHealth — Fusion Layer Methodology (Risk Indicator)

> **Purpose:** the exact rules behind the multimodal *risk indicator*, written so it can be lifted into the FYP report. Every number here is defined in `backend/src/screening/fusion/fusion.config.ts`; the logic is in `fusion.service.ts`; both are covered by unit tests with hand-computed expected values.

## 1. What this is — and is not

- It **is** a fixed, rule-based, weighted combination ("late fusion") of per-source scores. It has **no learned parameters**, nothing is fitted to data, and nothing is trained or fine-tuned.
- It **is not** a "prediction model", a trained classifier, or a diagnosis. Every output is labelled a **risk indicator / screening result**, and every response carries a disclaimer.
- The models it consumes (Hugging Face emotion, sentiment and zero-shot NLI models; DeepFace's facial-expression model; MediaPipe Face Mesh; Whisper) are all **pretrained and used for inference only**.
- **The weights and caps below are documented design choices, not clinically validated values.** They are a defensible starting point, and item 15 of the build plan includes a sensitivity analysis.

## 2. Inputs and how each becomes a 0–100 score

| Source | Input | Becomes |
|---|---|---|
| Questionnaires | PHQ-9, GAD-7, DASS-21, OCI-R totals / subscales | Piecewise-linear across each instrument's **published severity bands** (§3) |
| Text | Zero-shot depression / anxiety / stress language scores (0–1) from typed text, or from a voice transcript | score × 100 (mean of the ≤5 most recent in the window) |
| Facial | DeepFace emotion scores (0–1) | depression ← "sad" × 100; anxiety ← "fear" × 100 (mean of ≤5 recent) |
| Voice | speaking rate, pause count, duration, language | **recorded, not scored** (§6). The transcript contributes through the text source. |
| Eye contact, head pose | Face Mesh heuristics | **recorded, not scored** (§6) |

Condition ↔ source map: **depression** (PHQ-9, DASS-21 depression, text, facial-sad) · **anxiety** (GAD-7, DASS-21 anxiety, text, facial-fear) · **stress** (DASS-21 stress, text) · **OCD** (OCI-R only).

## 3. Questionnaire → risk mapping (published bands)

Within each band the mapping is linear between the band's edge values, so a "moderate" result sits mid-scale instead of being diluted by raw total ÷ maximum.

| Instrument | Band (raw score → risk at min → max) |
|---|---|
| PHQ-9 | 0–4 → 0–20 · 5–9 → 20–40 · 10–14 → 40–60 · 15–19 → 60–80 · 20–27 → 80–100 |
| GAD-7 | 0–4 → 0–25 · 5–9 → 25–50 · 10–14 → 50–75 · 15–21 → 75–100 |
| OCI-R | 0–20 → 0–50 · 21–72 → 50–100 (the published clinical cutoff of 21 is placed at 50) |
| DASS-21 depression (×2) | 0–9 → 0–20 · 10–13 → 20–40 · 14–20 → 40–60 · 21–27 → 60–80 · 28–42 → 80–100 |
| DASS-21 anxiety (×2) | 0–7 → 0–20 · 8–9 → 20–40 · 10–14 → 40–60 · 15–19 → 60–80 · 20–42 → 80–100 |
| DASS-21 stress (×2) | 0–14 → 0–20 · 15–18 → 20–40 · 19–25 → 40–60 · 26–33 → 60–80 · 34–42 → 80–100 |

If both PHQ-9 and DASS-21 exist for depression (or GAD-7 and DASS-21 for anxiety), their mapped scores are averaged into a single "questionnaire" source.

## 4. Combination rule

For each condition, over the sources **present**:

```
risk = Σ (wᵢ · scoreᵢ) / Σ wᵢ        w(questionnaire) = 0.70, w(text) = 0.20, w(facial) = 0.10
```

Weights are **renormalized over the sources present**, so a missing input never lowers a score (no penalty for incomplete data). The result is rounded to an integer 0–100. Display levels: **< 25 Low · < 50 Mild · < 75 Moderate · ≥ 75 High**.

**Worked example** (from the live end-to-end test): PHQ-9 total 12 → 50; text depression signal ≈ 1.3; facial "sad" 0.
`(0.7·50 + 0.2·1.3 + 0.1·0) / 1.0 = 35.3` → **depression 35** (the API returned 35). Anxiety: GAD-7 total 8 → 43.75, text ≈ 99.7, fear 0 → 50.6 → **51**.

## 5. Safeguards against over-reading weak signals

1. **No-questionnaire cap:** a risk with no validated questionnaire behind it is capped at **60** and marked `confidence: "low"` (`capped: true`). The text and facial models are neither calibrated nor validated for screening. In particular the zero-shot scores are strongly saturated (mostly near 0 or 1), and the anxiety and stress hypotheses overlap, so text alone could otherwise produce a top-of-scale number.
2. **Overall confidence** is `low` if *any* reported condition lacks a questionnaire.
3. **Recommendations:** "book a therapist" is suggested only for questionnaire-backed risks ≥ 50. A low-confidence result instead prompts a validated questionnaire.
4. **Recency windows** (an input stops counting when stale): PHQ-9 and GAD-7 14 days, DASS-21 7 days, OCI-R 30 days (each follows the instrument's own recall period); facial/voice/text signals 24 hours. The latest submission per instrument wins.
5. **Language:** the text models are English-only. Non-English speech is transcribed but **not emotion-scored**; it contributes nothing to the text source (a stated scoping decision, not a bug).

## 6. Recorded but deliberately not scored (v1)

Voice timing (speaking rate, pauses), eye contact and head pose are stored and shown to the user and therapist but carry **weight 0**. Speech-timing changes have been associated with depression (Cummins et al., 2015), but such features are strongly person- and context-dependent, and there is no per-person baseline or validated threshold here; inventing one would be false precision.

## 7. Crisis handling (independent of the numbers)

`crisisFlag` is set if PHQ-9 **item 9** (thoughts of self-harm) is non-zero within its window, or any analyzed text/transcript matched the shared crisis-keyword list (the same list journal and chatbot use). It appears on the assessment with an urgent helpline recommendation regardless of the risk values, and a `CRISIS_DETECTED` notification is raised at the time of the input. This rule is deliberately over-sensitive.

## 8. Data handling

Only **derived** numbers and labels are stored (`ScreeningSignal`): never an image, audio, transcript or typed text. Signals are deleted after **30 days**. `RiskAssessment` rows (risks, confidence, inputs used, breakdown) are kept so progress can be compared over time.

## 9. Known limitations (state these in the report)

- Weights, cap and windows are unvalidated design choices; the indicator has not been evaluated against clinical ground truth.
- The facial and text components are weak proxies (DeepFace expression accuracy on real-world images is limited; the emotion model has no "stress" class; zero-shot scores saturate).
- English-only text analysis; Roman-script non-English typed text (e.g. Roman Urdu) cannot be detected and is scored as English.
- A single frame cannot measure blink rate (always null); eye contact and head pose come from geometric heuristics.
- Untested on real turned-head photos, phone-mic recordings and non-English speech (open items for the evaluation write-up).
- Not a diagnostic tool; intended only to support self-awareness and to prompt professional help.

## 10. References (existence and bibliographic details checked)

- Kroenke K, Spitzer RL, Williams JBW. *The PHQ-9: validity of a brief depression severity measure.* J Gen Intern Med. 2001;16(9):606–613.
- Spitzer RL, Kroenke K, Williams JBW, Löwe B. *A brief measure for assessing generalized anxiety disorder: the GAD-7.* Arch Intern Med. 2006;166(10):1092–1097.
- Foa EB, Huppert JD, Leiberg S, et al. *The Obsessive-Compulsive Inventory: development and validation of a short version.* Psychol Assess. 2002;14(4):485–496. (Clinical cutoff: total ≥ 21.)
- Lovibond SH, Lovibond PF. *Manual for the Depression Anxiety Stress Scales* (2nd ed.). Sydney: Psychology Foundation; 1995.
- Henry JD, Crawford JR. *The short-form version of the Depression Anxiety Stress Scales (DASS-21): construct validity and normative data in a large non-clinical sample.* Br J Clin Psychol. 2005;44(2):227–239.
- Cummins N, Scherer S, Krajewski J, Schnieder S, Epps J, Quatieri TF. *A review of depression and suicide risk assessment using speech analysis.* Speech Communication. 2015;71.
- Baltrušaitis T, Ahuja C, Morency L-P. *Multimodal machine learning: a survey and taxonomy.* IEEE Trans Pattern Anal Mach Intell. 2019;41(2):423–443.

*Note:* the DASS-21 severity cut-offs used in §3 were confirmed against several secondary sources that agree with each other; the manual itself was not read. The PHQ-9 and GAD-7 band edges are the widely published standard ones.
