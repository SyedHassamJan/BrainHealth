# 1.4 Literature Review

This section describes current research trends and existing products related to the project, presents a comparative table of existing applications and their weaknesses, and explains how the proposed project addresses those limitations.

**Research trends.** Automated detection of depression and anxiety from behavioural signals is an active area of affective-computing research. Multimodal datasets such as DAIC-WOZ (Gratch et al., 2014), which contains recorded clinical-style interviews, and the AVEC depression-recognition challenges (Valstar et al., 2016) have shown that facial expressions, voice characteristics and spoken or written language each carry information about a person's emotional state, and that combining them generally gives a more complete picture than any single source. At the same time, pretrained models for facial expression recognition (for example, DeepFace), speech recognition (for example, OpenAI's Whisper) and text emotion classification (transformer models such as RoBERTa) have become freely available. This makes it practical to use such analysis in everyday applications without training new models. Alongside this research, digital mental-health products have grown rapidly. They include AI chatbots, mood trackers, meditation apps and online therapy platforms.

**Existing products.** Most existing applications focus on a single part of mental-health care: conversation, mood logging, relaxation or booking a therapist. None of the applications reviewed below combines validated clinical questionnaires with face, voice and text analysis, and few connect the results to the user's own therapist. Table 1.1 compares existing applications, their weaknesses and the proposed solutions.

**Table 1.1: Comparison of existing applications, their weaknesses and the proposed solutions**

| Application Name | Weakness | Proposed Project Solution |
|---|---|---|
| Wysa | AI chatbot with CBT-based exercises; analysis is limited to typed text, with no face or voice screening; human coaching is a paid add-on. | Combines chatbot and journal text analysis with facial, voice and questionnaire screening in one free platform. |
| Youper | AI chatbot and mood tracking based on self-reported text; advanced features require a subscription; no link to the user's own therapist. | Adds multimodal screening and links patients to their own therapists, who receive crisis alerts. |
| MindDoc (formerly Moodpath) | Questionnaire-based mood tracking that relies entirely on self-reported answers; no objective signals from face, voice or language. | Supplements validated questionnaires (PHQ-9, GAD-7, DASS-21, OCI-R) with face, voice and text analysis, combined by an explainable rule-based fusion layer. |
| Headspace / Calm | Focused on meditation, sleep and relaxation content; no clinical screening or risk indication; full content requires a subscription. | Provides guided breathing and self-help tools together with structured screening and progress history. |
| Daylio | Mood diary and habit tracker only; no analysis of entries, no clinical screening and no professional involvement. | Analyses journal entries for emotion and sentiment, and tracks screening results over time on a progress view. |
| Talkspace / BetterHelp | Paid online therapy subscriptions, mainly aimed at the US market; no automated screening between sessions. | Gives patients free screening and self-help between sessions, and gives therapists alerts when a patient's responses suggest a crisis. |
| Marham / Oladoc (Pakistan) | Doctor-booking platforms that include psychologists, but offer no screening, self-help tools or follow-up between appointments. | Combines therapist sessions with screening, mood check-ins, journalling, CBT exercises and an optional guardian link. |

**Summary of the gap.** Existing tools either rely only on what users report about themselves, or analyse a single signal such as text, and they rarely connect the results to a professional who can act on them. BrainHealth brings together validated questionnaires, pretrained face, voice and text models, a transparent rule-based fusion layer that produces a risk indicator (not a diagnosis), crisis alerts for linked therapists, and calming self-help tools in one platform with a web and mobile interface.

## References

- Gratch, J., Artstein, R., Lucas, G., Stratou, G., Scherer, S., Nazarian, A., Wood, R., Boberg, J., DeVault, D., Marsella, S., Traum, D., Rizzo, S. and Morency, L.-P. (2014). The Distress Analysis Interview Corpus of human and computer interviews. *Proceedings of the Ninth International Conference on Language Resources and Evaluation (LREC'14)*, pp. 3123–3128.
- Valstar, M., Gratch, J., Schuller, B., Ringeval, F., Lalanne, D., Torres Torres, M., Scherer, S., Stratou, G., Cowie, R. and Pantic, M. (2016). AVEC 2016: Depression, mood, and emotion recognition workshop and challenge. *Proceedings of the 6th International Workshop on Audio/Visual Emotion Challenge*, pp. 3–10.
