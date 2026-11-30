<div align="center">
<img alt="Identixia" src="https://raw.githubusercontent.com/identixia-IDV/identixia-assets/main/brand/logo.png" width="320"/>

<a href="https://identixia.com"><img src="https://img.shields.io/badge/Website-0F766E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
<a href="https://docs.identixia.com"><img src="https://img.shields.io/badge/Docs-0F766E?style=for-the-badge&logo=gitbook&logoColor=white" alt="Docs" /></a>
<a href="https://huggingface.co/Identixia"><img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
<a href="https://playground.identixia.com/"><img src="https://img.shields.io/badge/Playground-0F766E?style=for-the-badge&logo=cloudplayground&logoColor=white" alt="Playground" /></a>
</div>

<div align="center">

# <img src="https://cdn.simpleicons.org/android/3DDC84" width="32" height="32" alt="" /> Face Recognition and Liveness Detection SDK for Android | Identixia

</div>

On-device **Android face recognition SDK** and **face liveness detection SDK** from Identixia. Add face detection, face quality, face templates, one-to-many (1:N) identification, face tracking, and passive liveness (presentation attack detection) to a Kotlin or Java app. Images stay on the device. Nothing is uploaded to the Identixia cloud.

This repository is the release archive for the built libraries. Each git tag, such as `v1.0.1`, is the set of Android AARs for that version. Maven coordinates are published to GitHub Packages on this same repository.

<p><img src="https://img.shields.io/badge/On--device-0F766E?style=flat-square" alt="On-device" /> <img src="https://img.shields.io/badge/Face%20recognition-0F766E?style=flat-square" alt="Face recognition" /> <img src="https://img.shields.io/badge/Passive%20liveness-0F766E?style=flat-square" alt="Passive liveness" /> <img src="https://img.shields.io/badge/1%3AN%20identification-0F766E?style=flat-square" alt="1:N identification" /> <img src="https://img.shields.io/badge/Face%20templates-0F766E?style=flat-square" alt="Face templates" /> <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square" alt="Android" /> <img src="https://img.shields.io/badge/KYC%20ready-5A6573?style=flat-square" alt="KYC ready" /></p>

> Integration guide: [Face Recognition and Liveness Detection SDK for Android](https://docs.identixia.com/face-sdk/android).

## Libraries

| Maven coordinate | What it is |
| --- | --- |
| `com.identixia:facesdk-engine` | Packed model, inference runtime, detection, quality, recognition templates, passive liveness, tracking |
| `com.identixia:facesdk-camera` | CameraX capture that feeds the engine without a bitmap per frame |
| `com.identixia:facesdk-ui` | Jetpack Compose capture, enrolment, verification, and liveness screens |
| `com.identixia:facesdk-bom` | One version pin for the three modules above |

Current release: **1.1.0**. The files for each release are in `maven/com/identixia/`. `artifacts.json` records the size and SHA-256 of the current AARs.

## Install

GitHub Packages asks for a token even when the package is public. Put it in the user-level Gradle properties, not in the app repository.

```properties
# ~/.gradle/gradle.properties
# Windows: C:\Users\<you>\.gradle\gradle.properties
gpr.user=<github username>
gpr.key=<token with read:packages>
```

`settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        maven {
            url = uri("https://maven.pkg.github.com/identixia-IDV/facesdk-android")
            credentials {
                username = providers.gradleProperty("gpr.user").orNull
                password = providers.gradleProperty("gpr.key").orNull
            }
        }
        google()
        mavenCentral()
    }
}
```

`app/build.gradle.kts`:

```kotlin
dependencies {
    implementation(platform("com.identixia:facesdk-bom:1.1.0"))
    implementation("com.identixia:facesdk-engine")
    implementation("com.identixia:facesdk-camera")
    implementation("com.identixia:facesdk-ui")
}
```

The engine loads its own native libraries, so they must stay uncompressed:

```kotlin
android {
    defaultConfig {
        ndk { abiFilters += listOf("arm64-v8a", "armeabi-v7a") }
    }
    packaging {
        jniLibs { useLegacyPackaging = true }
    }
}
```

## Licence

A licence is checked on the device before the engine runs. It has to match this phone, this product, and this date:

- **Android runtime.** The key must list the Android platform. A Windows-only or Linux-only key is rejected.
- **Machine code.** The key is bound to this device. Call `IdentixiaFaceSdk.machineCode(context)` and send that string with the application id when you request a key.
- **Expiry.** A key with an expiry date stops working after that date. A zero expiry does not expire.
- **Product.** Face Recognition and Face Liveness are separate products. The key must include the product you call.

Email the machine code and application id to [contact@identixia.com](mailto:contact@identixia.com).

## Tags

Tags live in this repository, not in the Identixia source tree. From this directory:

```bash
git tag v1.1.0
git push origin v1.1.0
```

`origin` is `https://github.com/identixia-IDV/facesdk-android.git`. Do not reuse a version. If `1.1.0` is wrong, release `1.1.1`.
