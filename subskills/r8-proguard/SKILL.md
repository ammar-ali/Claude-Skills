---
name: r8-proguard
description: Configure and debug R8/ProGuard code shrinking, obfuscation and resource shrinking for Android release builds: keep rules, mapping files, release-only crashes, size reduction, reflection and library rules. Use when asked to enable minification, fix a crash that only happens in release, reduce APK/AAB size, or read an obfuscated stack trace.
---

# R8 / ProGuard

## 1. What R8 does
Release builds can **shrink** (remove unused code), **optimize**, **obfuscate** (rename) code, and, with `shrinkResources`, remove unused resources. It breaks code that finds classes/members **by name at runtime** (reflection, JSON/serialization by field names, JNI, `Class.forName`, XML-referenced classes it cannot see, enums by `valueOf`, WorkManager workers instantiated by name, Room/Retrofit models in some setups).

## 2. Enable (module `build.gradle.kts`)
```kotlin
buildTypes { release {
    isMinifyEnabled = true
    isShrinkResources = true
    proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
} }
```
`proguard-android-optimize.txt` is the standard base. Newer AGP versions enable stricter "full mode" by default: members not kept by a rule may be removed or made final more aggressively; read the R8 warnings.
Useful `gradle.properties` options on current AGP: `android.r8.optimizedResourceShrinking=true` (smaller resources; verify the app visually after enabling).

## 2b. Keep rules that are commonly needed
Libraries ship **consumer rules** automatically (Firebase, WorkManager, Room, Retrofit usually do). Add your own only for what **your** code reflects on:
```
# readable crash traces (line numbers) but hide source file names
-keepattributes SourceFile,LineNumberTable
-renamesourcefileattribute SourceFile
# models serialized by field name (Gson/Moshi reflection)
-keep class com.example.app.data.remote.dto.** { *; }
# a class created by name (e.g. in XML or via reflection)
-keep class com.example.app.SomeReflectedClass { <init>(); }
# enum used through valueOf/values
-keepclassmembers enum com.example.app.** { **[] $VALUES; public *; }
```
Prefer narrow rules (keep a class's constructor or members) over `-keep class ** { *; }`, which disables the benefit. Annotate with `@Keep` for small cases. Prefer libraries that need no reflection (kotlinx.serialization with generated serializers, Moshi codegen, Room KSP).

## 3. The mapping file (critical)
`app/build/outputs/mapping/release/mapping.txt` maps obfuscated names back. **Save it for every build that reaches users**, named by versionCode; upload to Play Console (the bundle upload includes it) and to Crashlytics (the Gradle plugin uploads it when configured, which needs a signed build task such as `uploadCrashlyticsMappingFileRelease`). Without it traces are unreadable. Manually decode: `retrace mapping.txt stacktrace.txt` (command-line tools `retrace`/`r8` in `cmdline-tools`).

## 4. Debug a release-only crash
1. Reproduce on the **release** build installed on an emulator/device (`./gradlew :app:assembleRelease` signed with the debug key if no keystore, or `installRelease`).
2. Decode the trace with the mapping of that build.
3. Typical errors: `ClassNotFoundException`, `NoSuchMethodException`, `NoSuchFieldError`, `Resources$NotFoundException` (shrunk resource referenced by name: use `res/raw/keep.xml` with `tools:keep="@drawable/ic_*"`), `JsonSyntaxException`/null fields (renamed model fields), `IllegalStateException` from a removed default constructor, enum `valueOf` failing, `InflateException` (view class name referenced in XML).
4. Read `build/outputs/mapping/release/usage.txt` (what was removed), `seeds.txt` (what is kept), `configuration.txt` (merged rules); R8 warnings say "missing class" - add `-dontwarn` only for classes you know are not used at runtime.
5. Add the narrowest keep rule; rebuild; confirm; add a smoke test checklist for release builds.

## 5. Reduce size
Check where bytes go: Android Studio APK Analyzer, `bundletool` size reports; common wins: remove unused libraries, avoid bundling ML models (use unbundled/Play-services variants), WebP/vector drawables, language and density splits through the App Bundle, `shrinkResources`, limit `resConfigs`/locales to those supported, avoid multiple JSON/HTTP/image libraries doing the same job, drop unused native ABIs (keep arm64-v8a and what you support). Measure before and after; verify the app after each change.

## 6. Checklist before every release
Release smoke-tested; mapping saved and uploaded; no missing-class warnings left unexplained; reflection users covered by narrow rules; resources referenced by name are kept; library consumer rules not overridden; crash reporter shows readable traces for a test crash from the release build.
