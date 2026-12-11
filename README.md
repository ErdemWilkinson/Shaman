# Shaman

An Android app for a first look at your symptoms before seeing a doctor. You answer a short
questionnaire, the app sends the answers to the Anthropic Claude API, and it shows a list of
possible conditions with a probability for each. It was my graduation project in the Computer
Programming programme at Karadeniz Technical University, Trabzon Vocational School.

> **Shaman does not diagnose anything.** It is not a replacement for a doctor or an
> examination; it only helps you go to the doctor better prepared.

The full project report (Turkish) is in [`docs/Shaman-Proje-Raporu.pdf`](docs/Shaman-Proje-Raporu.pdf).

## What it does

- **Questionnaire:** six steps that ask for the body region, symptoms, how long the complaint
  has lasted, severity, family history and lifestyle.
- **Analysis:** the answers go to the Claude API (`claude-haiku-4-5`), which returns possible
  conditions with their usual Turkish names and a probability for each.
- **Condition details:** causes, symptoms, treatment suggestions and when to see a doctor.
- **Accounts:** email and password sign-up and login with Firebase Authentication.
- **History:** each user's past analyses, stored in Cloud Firestore.

## Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Navigation Compose |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| Networking | Retrofit, OkHttp |
| AI | Anthropic Claude API (`claude-haiku-4-5`) |

## Code layout

```
app/src/main/java/
├── com/erdem/shaman/          # MainActivity, theme
├── network/                   # ClaudeApi, ClaudeRepository, ClaudeRequest
└── ui/
    ├── navigation/            # AppNavigation
    └── screens/               # Login, Register, SymptomFlow, Result, DiseaseDetail, Profile
```

The screens are Compose, with Navigation Compose between them. Analysis history lives under
`users/{userId}/history` in Firestore. API calls go through Retrofit and OkHttp, and an OkHttp
interceptor adds the API key and headers to each request.

## Running it

The repository has no API keys and no Firebase configuration, so you need your own.

1. Clone it:

   ```bash
   git clone https://github.com/ErdemWilkinson/Shaman.git
   cd Shaman
   ```

2. Firebase: create a project in the [Firebase Console](https://console.firebase.google.com/),
   add an Android app with the package name `com.erdem.shaman`, and turn on Authentication
   (email/password) and Cloud Firestore. Put the downloaded `google-services.json` in `app/`
   ([`app/google-services.json.example`](app/google-services.json.example) shows the shape).

3. Claude API key: create one in the [Anthropic Console](https://console.anthropic.com/), copy
   [`local.properties.example`](local.properties.example) to `local.properties` and fill it in:

   ```properties
   sdk.dir=/path/to/Android/Sdk
   CLAUDE_API_KEY=your-anthropic-api-key-here
   ```

   `local.properties` is ignored by git. The key is compiled into the app as
   `BuildConfig.CLAUDE_API_KEY`.

4. Firestore rules, so each user can only read and write their own data:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
         match /history/{document=**} {
           allow read, write: if request.auth != null && request.auth.uid == userId;
         }
       }
     }
   }
   ```

5. Open the project in Android Studio and run it, or build from the command line:

   ```bash
   ./gradlew assembleDebug
   ```

## Known limitation

The API key is compiled into the APK, so anyone with the APK can extract it. That is fine for
a student project run on your own device. A public release would need a small backend that
holds the key and forwards the requests.

## License

An academic graduation project with no open-source licence. Ask me before reusing it.
