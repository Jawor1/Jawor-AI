# JAWOR AI

Lightweight Russian AI assistant for Xiaomi Vela smartwatches.

## Version 0.5.1
- Redesigned main screen for a round 480×480 watch display.
- Large tap-to-start / tap-to-stop voice recording control.
- Voice recording uses Vela `system.record`; Xiaomi Watch S5 is listed as supported by Xiaomi's Vela documentation.
- Recorded WAV is uploaded to a no-key speech-to-text service (Whisper, Russian), then the transcript is sent to the AI endpoint.
- Manual Russian QWERTY keyboard is a separate full-screen mode with larger keys.
- Added answer playback through Vela `system.audio` using a no-key Google Translate TTS URL.
- Added manual replay button and optional automatic speech.
- New round icon asset and manifest path.

## External services and limitations
AI endpoint: `https://api.apisfreellm.com/v1/chat/completions`, model `free-ai`.
Speech-to-text: `https://notetakers.vipresearch.ca/stt/v1/transcribe`. Public documentation states no API key and a limit of 10 requests/day/IP.
Speech playback uses Google's public Translate TTS URL. This is an unofficial no-key endpoint, not a guaranteed public API.

Audio and question text are sent to third-party services. Do not dictate passwords or confidential information. Internet access is required. Free endpoints may rate-limit, change, or stop working.

## Build and testing
GitHub Actions builds the Vela package and uploads the RPK. A successful build verifies packaging only; microphone, upload, transcription, AI response, and audio playback must still be tested on a physical Xiaomi Watch S5.
