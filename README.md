# DK ULTRON — Android starter project

A Kotlin + Jetpack Compose Android starter app with a dark cyan sci-fi dashboard, Tamil-first speech recognition, text-to-speech, and a chat UI.

## Open in Android Studio
1. Install Android Studio (current stable) and Android SDK 35.
2. Extract this ZIP.
3. Open the `DK_ULTRON_Android` folder in Android Studio.
4. Let Gradle sync, then run on an Android phone or emulator (min SDK 26 / Android 8.0).
5. Allow microphone permission when prompted.

## What works now
- DK ULTRON home screen and chat interface.
- Microphone speech recognition using Android's speech service (configured Tamil India).
- Spoken assistant replies using Android TextToSpeech (Tamil voice if installed).
- Demo responses so the app can be tested immediately.

## Enable full AI replies
The Android app intentionally does **not** contain an OpenAI API key. APKs can be reverse-engineered, so a private key must never be embedded in the app.

Deploy a small HTTPS backend that:
- accepts `POST {"message":"..."}`,
- calls your chosen AI model using a secret stored on the server,
- returns `{"reply":"..."}`.

Then set `ULTRON_BACKEND_URL` in `MainActivity.kt` to that HTTPS endpoint and rebuild. Keep authentication, rate limits, and usage limits on the backend.

## Tamil + English
Speech recognition is currently configured for `ta-IN` (Tamil India). Text chat accepts both Tamil and English. Device speech services and installed voice packs determine available recognition and spoken-language quality. For stronger bilingual voice detection, the next iteration can add a language selector and separate Tamil/English recognition modes.

## Important limitations
This is a starter Android project, not a signed installable APK. It needs to be built in Android Studio. Phone actions such as calls, SMS, contacts, notifications, and always-listening wake words are not enabled; each requires separate implementation and clear Android permissions/user confirmation.
