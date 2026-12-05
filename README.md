# Design and Implementation of halo: An AI-Enhanced Migraine Monitoring, Patient Safety, Health Analytics, and Personalized Care Support System for iOS Using React Native, Expo, TypeScript, Firebase, and Groq AI (GPT-OSS 120B and Whisper), Following Agile Scrum Methodology

**halo** is a mobile app that helps people with migraine log attacks quickly, learn which treatments actually work for them, and share a clear report with their doctor. It is built with React Native (Expo), TypeScript, Firebase and Groq AI (GPT-OSS 120B and Whisper), by **BatWarriors LLC**.

> halo gives general information only and is not a substitute for medical advice. In an emergency, call 911.

|                       |                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------------- |
| **Current release**   | Sprint 3: the AI layer — Ask halo (with the red-flag check), AI insight on History and Trends, preventative alerts |
| **Next**              | Final Presentation (12 minutes)                                                                    |
| **Platform**          | iPhone and Android, through Expo Go (Expo SDK 58)                                                 |
| **Video walkthrough** | [Sprint 3](https://youtu.be/epBtHVunOsk) · [Sprint 2](https://youtu.be/BMcQFon5g9g) · [Sprint 1](https://youtu.be/q9u9FglU0hU) · [Proposal](https://youtu.be/Kb44Jap_8og) |
| **LinkedIn**          | [Sprint 3](https://lnkd.in/p/gRFcVj63) · [Sprint 2](https://lnkd.in/p/g-tYanVf) · [Sprint 1](https://www.linkedin.com/posts/krishnansmita_halo-ai-migraine-care-companion-sprint-activity-7524269944428072960-sfyS) · [Proposal](https://www.linkedin.com/posts/krishnansmita_halo-ai-powered-migraine-care-companion-activity-7511157599111847936-yD9V) |
| **Portfolio**         | [skrishnan83.github.io](https://skrishnan83.github.io/)                                            |

**Team:** BatWarriors LLC — Smita Krishnan (Developer), Sai Charan Beemara (Project Manager / Team Lead)
**Client/Advisor:** Dr. Visvasuresh Govindaswamy

---

## Sprint 3 features (implemented and tested)

| Feature | What it does |
| --- | --- |
| **Ask halo** | An AI chatbot on Home. Ask a question about migraine, or tap a suggestion. Answers are general information in plain words, never a diagnosis or a dose; questions that are not about migraine are politely refused. |
| **Red-flag check** | Before any AI call, halo checks the question on the phone for warning signs such as "worst headache", "worst migraine", "slurred" or "stiff neck". If one is found, a red box says "This could need urgent care… call 911". It works even without the AI. |
| **AI insight** | "Get AI Insight" on History and Trends explains your own numbers in plain words. Only the summary numbers are sent — never your email, notes or dates. "Refresh AI Insight" asks again. |
| **Preventative alerts** | "More attacks than usual", "Severe attacks this week" and "Medication on many days" appear on Home. They are plain rules, not AI, so the same logs always give the same alert. |
| **Severity words** | Every severity button shows its word: 1–3 "Mild", 4–6 "Moderate", 7–8 "Severe", 9–10 "Extreme". |
| **Let Someone Know** | At severity 8 to 10, a ready-made message opens in the share sheet; you choose who receives it. |

AI models (through the Groq API): `openai/gpt-oss-120b` for Ask halo and the AI insight; `whisper-large-v3-turbo` for voice notes.

## Sprint 2 features

Log a Migraine (severity, start time, symptoms, typed or voice note), offline save and sync, My Medications, rate relief ("How Did It Go?") with time to relief, History and Trends ("What helps", attacks per week), and a PDF report for the doctor. Details are in [`docs/sprint-2`](docs/sprint-2/README.md).

## Sprint 1 features

Splash, Welcome (the log-in screen), About halo, Create Account (15+ character password with a live checklist; a new account returns to log in), Log In (the third failed attempt opens Forgot Password), Forgot Password, staying logged in, Log Out, and private data protected by Firestore security rules. Details are in [`docs/sprint-1`](docs/sprint-1/README.md).

---

## Tech stack

- **React Native + Expo** (SDK 58), **TypeScript**
- **React Navigation** (native stack)
- **Firebase Authentication** (email and password) and **Cloud Firestore**
- **AsyncStorage** (log-in and the offline waiting list) and **NetInfo** (online or offline)
- **Groq API**: `whisper-large-v3-turbo` (voice notes) and `openai/gpt-oss-120b` (Ask halo, AI insight)
- **expo-audio**, **expo-print** and **expo-sharing**; React Native **Share** for "Let Someone Know"

## Project structure

```
app/
├── App.tsx                 # navigation: signed-out and signed-in screens
├── src/
│   ├── components/         # Button, Chip, FormField, HaloLogo, PasswordChecklist
│   ├── hooks/              # useAttacks: live list of attacks plus the waiting list
│   ├── screens/            # Splash, Welcome, About, Signup, ForgotPassword, Home,
│   │                       # QuickLog, Relief, Medications, History, AskHalo
│   ├── services/           # firebase, userProfile, attackQueue, medications,
│   │                       # transcribe, report, ai, insights, askHalo
│   ├── navigation/         # screen list
│   ├── theme/              # halo colors
│   └── utils/              # passwordRules, signupState, relief, stats, alerts
├── .env.example            # the variables you need (no real keys)
└── package.json
docs/
├── sprint-1/               # report, UI designs, test and feedback logs
└── sprint-2/               # report, UI designs, test and feedback logs
```

## Data in Cloud Firestore

```
users/{uid}                     # profile
users/{uid}/attacks/{attackId}  # each migraine log and its relief rating
users/{uid}/medications/{id}    # My Medications
```

Nothing from Ask halo is saved.

## Getting started

**You need:** Node.js (LTS), the **Expo Go** app on your phone, a Firebase project with **Email/Password** sign-in and **Cloud Firestore** turned on, and a Groq API key.

```bash
git clone https://github.com/skrishnan83/halo-migraine-companion.git
cd halo-migraine-companion
git switch Sprint3
cd app
npm install
npx expo start              # scan the QR code with Expo Go
```

If the phone can't reach the laptop, start with `npx expo start --tunnel`. Voice notes need the microphone turned on for Expo Go in the phone's Settings.

### Environment variables

All keys are read from `app/.env`, which is **never committed**. See [`app/.env.example`](app/.env.example):

```
EXPO_PUBLIC_FIREBASE_API_KEY=
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
EXPO_PUBLIC_FIREBASE_PROJECT_ID=
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
EXPO_PUBLIC_FIREBASE_APP_ID=
EXPO_PUBLIC_GROQ_API_KEY=
```

### Firestore security rules (pattern used)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Testing

The whole app was tested by hand on a real iPhone (Expo Go) with test accounts against the live Firebase project and the Groq AI service: **34 final tests, all passed on 11/27/2026**, with screenshots.

## Known issues

- The AI, voice notes and medication changes need internet; logs, relief ratings, alerts and the red-flag check work offline.
- The Groq key is inside the app for now; it should move to a server.
- AI wording can change between answers; the rules and the red-flag check keep it safe.

## Roadmap

| Sprint | Deliverable | Status |
| ------ | ----------- | ------ |
| 0 | Approved proposal and project repository | ✅ Done |
| 1 | Splash, Welcome, About halo, Create Account, Log In, Forgot Password | ✅ Done |
| 2 | Log a Migraine (voice note, Let Someone Know), offline sync, My Medications, relief ratings, History and Trends, PDF report | ✅ Done |
| 3 | AI layer: Ask halo, AI insight, preventative alerts | ✅ Done |
| 4 | Final Presentation | Planned |

**Future work:** scan a medicine box to add it, help to see the doctor, a user-set SOS warning, AI calls through a server, and — with consent — machine learning on collected data.

BatWarriors LLC
