# Free-Hand

Hands-free presentation and slide controller built for the **GDG Arequipa DevFest** hackathon using **Kotlin Multiplatform (Compose Multiplatform)** and **MediaPipe / OpenCV** real-time hand-gesture tracking.

## Overview

Free-Hand lets speakers and educators control presentation slides without touching a keyboard or mouse by tracking hand landmarks and finger gestures in real time across multiple platforms, paired with a Python computer-vision prototype.

## Project Structure

| Path | Description |
| --- | --- |
| `shared/` | Shared Kotlin Multiplatform logic and Compose UI (`com.example.hakatron`: `App.kt`, `HandSkeletonMath.kt`, `LectureModels.kt`, `PlatformHandTracker.kt`, `SlideCanvasComponents.kt`, `TeacherHudComponents.kt`) |
| `androidApp/` | Android application entry point |
| `iosApp/` | iOS application project |
| `webApp/` | Web target entry point |
| `hands_free_teacher.py` | Python prototype using OpenCV and MediaPipe Hand Landmarker for gesture recognition |
| `hand_landmarker.task` | Pre-trained MediaPipe Hand Landmarker model |

## Tech Stack

- **Cross-Platform UI & Shared Logic:** Kotlin, Kotlin Multiplatform (KMP), Compose Multiplatform
- **Computer Vision & Gesture Tracking:** Python, MediaPipe (`hand_landmarker.task`), OpenCV
- **Targets:** Android, iOS, Web

## Getting Started

### Kotlin Multiplatform App
```bash
# Build Android app
./gradlew :androidApp:assembleDebug
```
For iOS, open the Xcode project inside `iosApp/`.

### Python Hand-Tracking Prototype
```bash
pip install opencv-python mediapipe
python hands_free_teacher.py
```
