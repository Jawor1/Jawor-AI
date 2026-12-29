# JAWOR AI

Lightweight Russian voice-assistant concept for Xiaomi Vela smartwatches.

## Current MVP status

- Russian-first watch interface.
- Round launcher icon concept and round microphone control.
- Speech-output preference toggle (UI only at this stage).
- Voice recognition, network requests and answer playback are not yet implemented.
- A system home-screen widget is not yet confirmed as supported by the target firmware/API.

## Build

GitHub Actions runs on pushes to `main` or manually from **Actions → Build JAWOR AI**.
The workflow installs `aiot-toolkit`, builds the Vela app, verifies that a non-empty `.rpk` exists, and uploads it as an artifact.

A successful CI build does not prove that the app works on the physical Xiaomi Watch S5. Install and test the RPK on the watch before treating any feature as complete.
