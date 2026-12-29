# VedaVerse

An Ayurveda-based wellness app in English and Hindi. A short quiz estimates your body constitution (dosha) on the device, a rule engine turns it into a daily plan, and an AI assistant answers everyday wellness questions behind safety checks.

Built by a team for the GDG Aravalli Build Championship, where it won 1st place.

> **Not medical advice.** VedaVerse is a prototype. It does not diagnose, prescribe or recommend doses.

## Features

- **Dosha quiz:** 18 questions about lifelong traits, scored on the device, plus 6 about the last two weeks.
- **Daily plan:** a rule engine suggests routines, food habits, breathing and movement, with a reason for each. It never suggests herbs or medicines.
- **Ayu Buddy:** a Gemini chat assistant with voice input and speech.
- **Safety checks:** each message is checked on the device before it reaches Gemini, and each answer is checked again. Emergencies, self-harm, and medicine or herb questions are routed to helplines or a practitioner.
- **Lab report scan:** reads test values from a photo or PDF with Gemini, or from a photo on the phone with ML Kit.
- **English and Hindi** across the app.

## How it works

```mermaid
flowchart LR
    Q[Quiz answers] --> M[On-device dosha model]
    M --> E[Rule engine]
    I[Health intake] --> E
    E --> P[Daily plan]
    C[Chat message] --> S1[Safety check]
    S1 -->|safe| G[Gemini]
    G --> S2[Safety check]
    S2 --> A[Answer]
    S1 -->|blocked| H[Helpline or practitioner]
    S2 -->|blocked| H
```

## The dosha model

A softmax logistic regression trained with scikit-learn. The app runs it in pure Dart, and a TensorFlow Lite version is also exported.

| Version | Questions | Accuracy |
|---|---|---|
| Earlier | 30 | 88.8% |
| **Current** | **18** | **87.7%** |

Version 3 asks 12 fewer questions for about 1 point of accuracy.

**These figures come from synthetic data** generated from Ayurvedic rules. They are not clinical accuracy. See [ml/README.md](ml/README.md) for the method and training steps.

## Run it

You need Flutter with Dart 3.9.2 or later.

```bash
git clone https://github.com/Ishanbajaj0911/Veda-Verse.git
cd Veda-Verse
flutter pub get
flutter run
```

The quiz and daily plan work without an API key. For Gemini features, add your own key in the app's Settings.

Run the tests with:

```bash
flutter test
```

## Project layout

| Folder | Contents |
|---|---|
| `lib/screens` | App screens |
| `lib/ml` | On-device dosha scoring |
| `lib/engine` | Daily plan rules |
| `lib/ai` | Gemini client, safety checks and document reading |
| `lib/l10n` | Hindi translations |
| `ml` | Dataset generation, training and export |
| `test` | Unit and widget tests |

## Limitations

- The model has not been tested on real users or checked against practitioners' assessments.
- Safety checks match known phrases, so they can miss some wording.
- The practitioner directory uses sample profiles, and bookings are a demo.

## Tech stack

Flutter, Dart, Python, scikit-learn, TensorFlow Lite, Gemini API, Google ML Kit
