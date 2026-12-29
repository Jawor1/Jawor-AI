# JAWOR AI

Lightweight Russian AI assistant for Xiaomi Vela smartwatches.

## Current MVP

- Russian-first watch interface with a compact on-screen keyboard.
- Short-answer AI chat through a public no-key endpoint.
- Prompt tuned for concise, direct answers in Russian.
- Voice recognition, spoken response playback, and a real system widget are not yet implemented or confirmed on Xiaomi Watch S5.

## AI service

The current prototype calls the third-party API at `https://api.apisfreellm.com/v1/chat/completions` using model `free-ai`, without an API key or account according to the provider's published documentation. This is an external community service: availability, privacy practices, and rate limits can change. Do not send passwords, personal information, or confidential data. The app requires internet access on the watch.

## Build

GitHub Actions runs on pushes to `main` or manually from **Actions → Build JAWOR AI**.
The workflow installs `aiot-toolkit`, builds the Vela app, verifies that a non-empty `.rpk` exists, and uploads it as an artifact.

A successful CI build does not prove that the app works on the physical Xiaomi Watch S5. Install and test the RPK on the watch before treating any feature as complete.
