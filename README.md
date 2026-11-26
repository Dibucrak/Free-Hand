# Free-Hand (AulaAir)

**Hands-free presentation and slide controller** built for the **GDG Arequipa DevFest** hackathon, combining a **Kotlin Multiplatform (Compose Multiplatform)** cross-platform presenter app with real-time **MediaPipe & OpenCV** hand-gesture tracking.

## ✨ Overview

Free-Hand lets speakers and educators control slides, laser-point, and interact with a presentation canvas completely hands-free using webcam hand-landmark detection:
- **Real-time hand tracking & gesture recognition** powered by MediaPipe `HandLandmarker` (`hand_landmarker.task`) and OpenCV
- **Cross-platform presenter UI** built with Compose Multiplatform targeting Web (Kotlin/Wasm & JS), Android, and iOS
- **Interactive slide canvas & teacher HUD** with live hand-skeleton telemetry, laser pointer coordinates, pinch detection, and swipe navigation

## 🏗️ Architecture & Key Components

| Path | Role |
|------|------|
| `shared/` (`com.example.hakatron`) | Shared KMP logic and Compose Multiplatform UI across all targets |
| ├─ `App.kt` | Main Compose Multiplatform application entry point |
| ├─ `PlatformHandTracker.kt` | Multiplatform `expect` / `actual` camera & `LiveHandTelemetry` contract |
| ├─ `HandSkeletonMath.kt` | Hand landmark geometry and skeleton math utilities |
| ├─ `LectureModels.kt` | Slide, lecture, and `TeacherGesture` state models |
| ├─ `SlideCanvasComponents.kt` | Presentation slide canvas and pointer/annotation UI |
| └─ `TeacherHudComponents.kt` | Live gesture HUD and hand-tracking overlay components |
| `androidApp/` | Android application entry point |
| `iosApp/` | iOS SwiftUI wrapper for the Compose Multiplatform UI |
| `webApp/` | Web application targeting Kotlin/Wasm and Kotlin/JS |
| `hands_free_teacher.py` | Standalone Python desktop controller using OpenCV, MediaPipe, and PyAutoGUI |
| `hand_landmarker.task` | Pre-trained MediaPipe HandLandmarker model file |

## 🛠️ Tech Stack

- **Kotlin Multiplatform & Compose Multiplatform** (Kotlin `2.4.21`, Compose `1.12.2`)
- **Targets:** Android, iOS (SwiftUI host), Web (Kotlin/Wasm & JS)
- **Computer Vision & Desktop Control:** Python 3, MediaPipe Tasks (`HandLandmarker`), OpenCV (`opencv-python`), PyAutoGUI

## 🚀 Getting Started

### Kotlin Multiplatform App

- **Web (Wasm — recommended for modern browsers):**
  ```bash
  ./gradlew :webApp:wasmJsBrowserDevelopmentRun
  ```
- **Web (JS):**
  ```bash
  ./gradlew :webApp:jsBrowserDevelopmentRun
  ```
- **Android:**
  ```bash
  ./gradlew :androidApp:assembleDebug
  ```
- **iOS:** Open the `iosApp/` directory in Xcode and run on a simulator or device.

### Python Desktop Gesture Controller

```bash
pip install mediapipe opencv-python pyautogui
python hands_free_teacher.py
```

### Running Tests

```bash
./gradlew :shared:testAndroidHostTest
./gradlew :shared:wasmJsTest
./gradlew :shared:jsTest
./gradlew :shared:iosSimulatorArm64Test
```
