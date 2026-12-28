# MMA Training AI — Android Studio starter project

This is a native Android (Kotlin + Jetpack Compose) starter project.

## Included
- Red/black MMA Training AI interface
- First-launch profile (name, age, optional weight)
- Local profile and XP persistence
- Dashboard and level/XP progress
- Android text-to-speech coach with selectable movement/fitness cues
- CameraX front-camera preview (permission requested at runtime)
- Virtual on-screen cue pads and random spoken movement prompts
- General balanced meal ideas
- Short non-contact movement session timer

## Important limitations
This is a starter build, not a finished commercial AI product:
- Camera preview is implemented, but AI body/pose tracking and automatic punch recognition are NOT implemented.
- The virtual pads are visual prompts, not physical targets.
- “AI sparring” is currently a guided, non-contact cue simulator, not an autonomous opponent.
- No cloud AI service, account system, or online sync is connected.
- App size depends on build settings and device architecture; the 80 MB target is not guaranteed.

## Build an APK
1. Install Android Studio on a computer.
2. Open this project folder in Android Studio.
3. Allow Gradle sync and install the Android SDK 35 if prompted.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Find the debug APK under `app/build/outputs/apk/debug/`.

A computer with Android Studio/SDK is required to compile this source into an APK.
