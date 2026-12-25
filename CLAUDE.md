# Agent Project Instructions: 12th Botany Question Bank

This repository (`12th-botany_questions`) is a dedicated question bank for **Tamil Nadu State Board Class 12 Botany / Bio-Botany**.
It follows the **Gurukulams Design System** (`choose-the-best` format) and stores interactive 1-mark MCQs.

## Directory Layout & Chapters

All questions are located under `questions/botany/<chapter>/`:

1. `asexual-and-sexual-reproduction-in-plants` - தாவரங்களில் பாலிலா இனப்பெருக்கம் மற்றும் பாலினப்பெருக்கம்
2. `classical-genetics` - பாரம்பரிய மரபியல்
3. `chromosomal-basis-of-inheritance` - குரோமோசோம் அடிப்படையிலான பாரம்பரியம்
4. `principles-and-processes-of-biotechnology` - உயிரிதொழில்நுட்பவியல் நெறிமுறைகளும் செயல்முறைகளும்
5. `plant-tissue-culture` - தாவர திசு வளர்ப்பு
6. `principles-of-ecology` - சூழ்நிலையியல் கோட்பாடுகள்
7. `ecosystem` - சூழல்மண்டலம்
8. `environmental-issues` - சுற்றுச்சூழல் பிரச்சினைகள்
9. `plant-breeding` - பயிர் பெருக்கம்
10. `economically-useful-plants-and-entrepreneurial-botany` - பொருளாதாரப் பயனுள்ள தாவரங்களும் தொழில்முனைவுத் தாவரவியலும்

For each question number `<n>`, two files MUST be created:
- English: `questions/botany/<chapter>/<n>.md`
- Tamil: `questions/botany/<chapter>/<n>_ta.md`

## Standard Output Schema

```markdown
---
tags:
  - textbook
  - 1-marks
choices:
  - <distractor 1>
  - <distractor 2>
  - <distractor 3>
answers:
  - <correct answer>
---

<Clean question text without leading numbers>

---

<Factual, truth-based biological reasoning and justification>
```

