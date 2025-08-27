# Calculator (Flutter App)

A very simple **Flutter calculator application** with a **single screen** and a **lovely, minimal UI**. Built **only with Dart & Flutter**.

> This document is designed as a ready-to-use `README.md` for your repository: `BehradGh9731/calculator`.

---

## 📸 Preview

![image alt](https://github.com/BehradGh9731/calculator/blob/5e6c5fe0b7ccc68f755b82acee4a6c968ca240f5/1.jpg)

---

## ✨ Features

* **One screen only**
* Simple and clean calculator UI
* Basic operations (add, subtract, multiply, divide)
* Built entirely with Flutter widgets

---

## 🧱 Project Structure (typical)

```
calculator/
├─ lib/
│  ├─ main.dart              # App entry
│  ├─ CalculatorScreen.dart  # Contains calculator logic & UI
├─ assets/                   # Images, icons
├─ pubspec.yaml              # Dependencies & assets
└─ README.md                 # This file
```

---

## 🔧 Requirements

* **Flutter SDK** 3.x or newer (includes Dart SDK)
* A configured device or emulator:

  * Android emulator / physical device with USB debugging
  * iOS Simulator / physical device (macOS + Xcode required)
  * Or Flutter Web via Chrome (optional)

Check your setup:

```bash
flutter --version
flutter doctor
```

---

## 🚀 Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/BehradGh9731/calculator.git
   cd calculator
   ```
2. **Fetch packages**

   ```bash
   flutter pub get
   ```

---

## ▶️ Run the Program (Dart & Flutter only)

> The app is runnable directly with Flutter CLI — no other tools needed.

* **Run on the currently selected device**

  ```bash
  flutter run
  ```

* **Select a specific device** (list devices):

  ```bash
  flutter devices
  flutter run -d <device_id>
  ```

* **Run on Web (optional, if enabled)**

  ```bash
  flutter run -d chrome
  ```

> If you don’t see any devices, start an emulator or connect a physical device.

---

## 📦 Build (Flutter CLI)

* **Android APK (release)**

  ```bash
  flutter build apk --release
  ```
* **iOS (release)**

  ```bash
  flutter build ios --release
  ```
* **Web (release)**

  ```bash
  flutter build web --release
  ```

> Note: iOS release builds require macOS and Xcode.

---

## 🧭 UI Overview

* `Scaffold` with background color
* Display area for results
* Grid of buttons for digits & operations
* Buttons implemented with \`Eleva
