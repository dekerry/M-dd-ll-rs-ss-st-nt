# Mâddøllãrs Ãssîstånt — Android starter

This is the first source-code starter for the Android app. It is **not yet an APK/AAB** and is not published.

## What is included
- Expo / React Native Android app shell
- Branded chat interface
- Chat client connected to a separate secure Node.js server
- Server endpoint that calls the OpenAI Responses API without exposing the API key in the mobile app

## Requirements
- Node.js 20+
- Expo Go for a quick development preview, or Android Studio / EAS Build for an installable Android package
- A server host for the backend
- An OpenAI API key for live AI responses (API usage is billed separately)

## Run the mobile app
1. Install Node.js.
2. In this folder run `npm install`.
3. Run `npx expo start`.
4. Scan the QR code with Expo Go.

Before live chat works, set `API_URL` in `App.js` to your deployed server address.

## Run the AI server
1. Open the `server` folder and run `npm install`.
2. Copy `.env.example` to `.env`.
3. Put your API key in `.env`. Never put the secret key in the mobile app or share it publicly.
4. Run `npm start`.
5. Deploy the server using HTTPS before connecting a public app.

## Build for Google Play
Use Expo Application Services (EAS) to create an Android App Bundle (AAB), then test it and submit it through your own Google Play Console account. Store publication requires account setup, policy forms, privacy disclosures, testing and Google's review. The package name is `com.maddollars.assistant`; choose it carefully because Play package IDs are difficult to change after publishing.

## Important status
This source is an initial starter, not a finished production agent. Authentication, rate limiting, abuse prevention, privacy policy, file upload handling, voice/image features, accessibility testing and production monitoring still need implementation before public release.
