# JAWOR AI

Lightweight Russian AI assistant for Xiaomi Vela smartwatches.

## Current prototype

- Russian-first interface with a compact on-screen keyboard.
- Short-answer AI chat through a public no-key endpoint.
- Experimental voice input: records up to 6 seconds on Xiaomi Watch S5, uploads the WAV file to a public speech-to-text service, then submits the transcript to the AI.
- Voice recognition service currently used: `https://notetakers.vipresearch.ca/stt/v1/transcribe` (Whisper, Russian). The public service advertises 10 requests/day/IP and no API key; availability and limits are not guaranteed.
- Spoken answer playback and a real system widget are not yet implemented or confirmed.

## External services and privacy

AI endpoint: `https://api.apisfreellm.com/v1/chat/completions`, model `free-ai`, no API key according to provider documentation.
Speech endpoint: `https://notetakers.vipresearch.ca/stt/v1/transcribe`, no API key according to its published docs.

Both are third-party services. Audio and question text leave the watch and are processed by those providers. Do not dictate passwords, personal information, or confidential material. Internet access is required. Free services can change or become unavailable.

## Build

GitHub Actions runs on pushes to `main` or manually from **Actions → Build JAWOR AI**.
The workflow builds the Vela app, verifies that a non-empty `.rpk` exists, and uploads it as an artifact.

A successful CI build does not prove that the app works on the physical Xiaomi Watch S5. Test microphone permission, audio upload, transcription, and AI response on the watch.
