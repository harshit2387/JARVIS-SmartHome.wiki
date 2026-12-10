# JARVIS SmartHome Wiki

Welcome to the documentation hub for **JARVIS-SmartHome**. This wiki tracks system architecture, hardware/firmware workflows, Android app setup, and release milestones.

---

## 1. Project Overview
JARVIS-SmartHome is a connected smart-home system combining an **Android control app** with **embedded microcontroller firmware** (such as ESP32 nodes) and automated **GitHub Actions** CI/CD checks.

### Core Goals
- Monitor and control smart-home devices reliably from Android.
- Keep firmware builds and Android unit tests/debug builds green on every push.
- Document wiring, setup steps, and architecture decisions as features evolve.

---

## 2. System Architecture
- **Android Client (`app/`):** User interface, device state controls, and local/network communication with smart-home nodes.
- **Embedded Firmware:** Microcontroller sketches/modules (built via Arduino CLI / ESP32 toolchain) handling sensors, actuators, and device connectivity.
- **CI/CD Pipeline (`.github/workflows/ci.yml`):**
  - `android-ci`: Runs unit tests (`:app:testDebugUnitTest`) and assembles the debug APK (`:app:assembleDebug`).
  - `firmware-ci`: Installs `arduino-cli`, configures board packages/libraries, and compiles firmware.
  - `release`: Handles release packaging when triggered.

---

## 3. Hardware & Firmware Setup
1. Install **Arduino CLI** and required ESP32 board cores/libraries.
2. Connect your microcontroller node over USB and verify the serial port.
3. Compile and flash the firmware sketch for your target board.
4. Confirm network/device connectivity before pairing with the Android app.

> *Tip: Add exact pinouts, sensor models, and board definitions here as you finalize hardware revisions.*

---

## 4. Android App Setup
1. Open the project with a compatible **JDK** and **Android SDK** configured.
2. Run unit tests:
   ./gradlew :app:testDebugUnitTest
3. Build the debug APK:
   ./gradlew :app:assembleDebug

---

## 5. Roadmap & Links
- Track active tasks and milestones in **Projects**.
- Inspect build runs and artifacts (such as `jarvis-debug-apk`) in **Actions**.
- Report bugs or feature ideas in **Issues**.