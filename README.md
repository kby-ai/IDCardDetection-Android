<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# ID Card Detection SDK for Android

This repository demonstrates ID document detection on Android using KBY-AI technology. It detects and automatically captures ID cards, passports, and driver's licenses with the device camera, providing the first step in an ID scanning or eKYC workflow.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com/help/product/id-card-sdk)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

## Try the APK

### Google Play

<a href="https://play.google.com/store/apps/details?id=com.kbyai.idcardrecognition" target="_blank">
  <img alt="Get it on Google Play" src="https://user-images.githubusercontent.com/125717930/230804673-17c99e7d-6a21-4a64-8b9e-a465142da148.png" height=80/>
</a>

## Screenshots

<p float="left">
  <img alt="Android ID card detection screenshot 1" src="https://github.com/user-attachments/assets/01cf09e4-2897-4cdc-8925-4f5d821e14a7" width=240/>
  <img alt="Android ID card detection screenshot 2" src="https://github.com/user-attachments/assets/97fe33d6-c311-4a58-8c7e-bf44d6733962" width=240/>
</p>

### ID Card Detection SDK Features

  | Supported ID Type      | Functionalities | Release Type |
  |------------------|------------------|------------------|
  | ID Card        | Front/Back Side Detection   | Android (Kotlin & Java) |
  | Passport        | ID Document Coordinates    | Web Front-end (JavaScript) |
  | Driver License        | Auto-Capture    | Server-Linux (Python) |
  |         | ID Documents from 200+ Countries        |  |

### ID Card Recognition Repositories

  | No.      | Repository | Release Type |
  |------------------|------------------|------------------|
  | 1        | [ID Card Recognition - Android](https://github.com/kby-ai/IDCardRecognition-Android)    | Android |
  | 2        | [ID Card Recognition - iOS](https://github.com/kby-ai/IDCardRecognition-iOS)    | iOS |
  | 3        | [ID Card Recognition - Flutter](https://github.com/kby-ai/IDCardRecognition-Flutter)    | Flutter |
  | 4        | [ID Auto Capture - React](https://github.com/kby-ai/ID-document-capture-React)    | Web Front-end |
  | 5        | [ID Card Recognition - Windows](https://github.com/kby-ai/IDCardRecognition-Windows)        | Server-Windows |
  | 6        | [ID Card Recognition - Linux](https://github.com/kby-ai/IDCardRecognition-Docker)        | Server-Linux |
  | 7        | [ID Card Recognition - C#](https://github.com/kby-ai/IDCardRecognition-CSharp-.NET)        | Server-Windows |
  | ➡️        | <b>[ID Card Detection - Android](https://github.com/kby-ai/IDCardDetection-Android)</b>    | <b>Android</b> |

## SDK License

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/IDCardDetection-Android/blob/de499ea57181ced13efa67ffe0b78a2a43178a9b/app/src/main/java/com/kbyai/iddetect/CameraActivityKt.kt#L48-L56

To request a license, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## How to Run

  Build and run this project in Android Studio on a physical Android device, not an emulator. Once it works, you are ready to integrate the SDK into your own project.

## About SDK

### 1. Setup

1. Build and run this project in Android Studio on a physical Android device, not an emulator. Once it works, you are ready to integrate the SDK into your own project.
Then copy the `iddetectsdk` folder to the root of your project.

2. Add the SDK to your project in `settings.gradle`.
```bash
include ':iddetectsdk'
```

3. Add the dependency to your `build.gradle` file.
```bash
implementation project(path: ':iddetectsdk')
```

### 2. Initializing the SDK

**Step 1**

Activate the SDK with the license key you received.
```kotlin
IDDetectSDK.setActivation("...")
```

Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 2**

After activation, initialize the SDK.
```kotlin
IDDetectSDK.init(assets);
```
Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.
