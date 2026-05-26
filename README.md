# 🎨 Real-Time Collaborative Mobile App — Engineering Case Study

> A two-user real-time sync Android app featuring custom lockscreen canvas, native plugin work, self-hosted Matrix backend, and health tracking. Built solo over 33+ release iterations.

[![Platform](https://img.shields.io/badge/platform-Android-3DDC84)]()
[![Stack](https://img.shields.io/badge/stack-TS%20%2B%20React%20%2B%20Capacitor-3178C6)]()
[![Backend](https://img.shields.io/badge/backend-Matrix%20%2F%20Conduwuit-000000)]()
[![Native](https://img.shields.io/badge/native-5%20Android%20plugins-FF6F00)]()
[![Status](https://img.shields.io/badge/status-production-success)]()

---

## 🎯 What It Does

A real-time collaborative Android app where two users sync drawings, share lock-screen canvas surfaces, exchange messages, and track health/diet data — all over a self-hosted Matrix backend.

> 🔒 Source code and infrastructure details are private — this is a non-commercial production app. Engineering details and code samples available on request.

---

## 🏗️ Technical Highlights

| Capability | What's Hard About It |
|---|---|
| **Custom lockscreen with live drawing** | Android doesn't allow drawing over system keyguard — solved via `setShowWhenLocked` + FullScreenIntent (WhatsApp call pattern) |
| **5 native Android plugins** | StepCounterPlugin, WallpaperPlugin, BiometricPlugin, LockScreenService, BootReceiver — each requiring AndroidManifest permissions, JNI bridge, and Capacitor plugin registration |
| **Background Activity Start (BAS) bypass** | Android 10+ blocks background services from launching activities — solved via FullScreenIntent notification with `CATEGORY_CALL` priority |
| **Real-time canvas sync** | Custom chunked stroke streaming over Matrix events with echo filtering, sequence numbers, and progressive rendering (~150ms latency) |
| **Self-hosted Matrix backend** | Conduwuit (Rust Matrix server) configured with E2E encryption, custom event types, and strict JSON int handling for state syncs |
| **WebRTC mobile screen share** | TURN server (UDP 3478 / TCP 5349) configured for NAT traversal on cellular networks |
| **OTA update system** | Custom webBuildId polling every 30s → banner notification → APK download via signed download endpoint |

---

## 🏛️ Architecture

```mermaid
graph TB
    A[React + Vite Web Client] --> B[Capacitor Native Bridge]
    B --> C[5 Custom Android Plugins]
    C --> C1[StepCounterPlugin<br/>Sensor.TYPE_STEP_COUNTER]
    C --> C2[WallpaperPlugin<br/>KeyguardManager]
    C --> C3[BiometricPlugin<br/>BiometricPrompt]
    C --> C4[LockScreenService<br/>FullScreenIntent]
    C --> C5[BootReceiver<br/>LOCKED_BOOT_COMPLETED]
    A --> D[Matrix JS SDK]
    D --> E[Self-Hosted Conduwuit Server]
    E --> F[Custom Event Types]
    F --> F1[s.canvas.stroke.chunk]
    F --> F2[s.health.profile]
    F --> F3[s.health.meal]
    F --> F4[s.health.weight]
    F --> F5[s.health.steps]
