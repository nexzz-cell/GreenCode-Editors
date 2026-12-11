# GreenCode Editors

Android-first code editor built with Kotlin and Java, with a Java Swing desktop companion.

<p align="center">
  <img src="docs/icon.svg" width="112" alt="GreenCode Editors app icon" />
</p>

## App preview

<p align="center">
  <img src="docs/full-ui-overview.svg" alt="GreenCode Editors full interface overview showing Home, Editor, Builder, Settings, and Preview screens" width="100%" />
</p>

> **Preview note:** The five-screen image is a conceptual interface overview based on the supplied project structure and feature set. It is not a captured screenshot from a running APK; individual controls and visual details may differ from the implemented source.

## Project structure

```text
app/                 Android application
  src/main/java/     Kotlin and Java application source
  src/main/assets/   Starter project templates
  src/main/res/      Layouts, menus, icons, themes and resources
builder/             Shared builder blueprint JSON files
desktop/             Java Swing desktop companion
.github/workflows/   Android, desktop, iOS and CI workflows
docs/                Builder/platform documentation and preview assets
gradle/wrapper/      Gradle wrapper configuration
```

## Android app

- Application ID: `com.greencode.editors`
- Source version: `1.0.0`
- Minimum SDK: Android 8.0 (API 26)
- Compile SDK / Target SDK: 35
- Language: Kotlin and Java
- Java/Kotlin target: 17

### Main capabilities

- Code editor with syntax highlighting for the language definitions included in the project.
- Project explorer, starter files, editor tabs, search, find/replace, undo/redo, save and auto-save.
- HTML, JavaScript, CSS and Markdown preview/run support as implemented in the app.
- JSON and XML validation tools.
- Builder workspace using shared Android, iOS and PC/laptop JSON blueprints.
- Workflow template generation and project ZIP export.
- Home, Editor, Tools and Settings sections, with app menus, share/export actions and adaptive launcher icon.

Syntax highlighting does not mean every language can be executed. Languages without an included runtime are for editing and related text tools only.

## App icon and interface assets

- The icon displayed above is the project's own artwork from `docs/icon.svg`.
- The Android adaptive launcher icon is defined by `app/src/main/res/drawable/ic_launcher_foreground.xml`, `ic_launcher_background.xml`, and the adaptive icon XML files in `mipmap-anydpi-v26/`.
- Individual interface icons are the original vector drawable resources in `app/src/main/res/drawable/`. They are not replaced by unrelated icon packs.

## Requirements

- JDK 17
- Android SDK Platform 35
- Gradle wrapper included in the repository

## Build Android APK

Linux/macOS:

```bash
chmod +x gradlew
./gradlew :app:assembleDebug
```

Windows:

```bat
gradlew.bat :app:assembleDebug
```

APK output:

```text
app/build/outputs/apk/debug/app-debug.apk
```

Build a release APK:

```bash
./gradlew :app:assembleRelease
```

Optional release signing reads these environment variables: `GC_KEYSTORE_PATH`, `GC_KEYSTORE_PASSWORD`, `GC_KEY_ALIAS`, and `GC_KEY_PASSWORD`.

## Build desktop companion

```bash
./gradlew :desktop:build
```

## GitHub Actions

Workflow files are stored in `.github/workflows/`. Review each workflow for its trigger and build steps. The Android project can also be built locally with the commands above.

## Runtime and storage notes

- The Android manifest does not request runtime permissions; project files are managed in app-private storage.
- Execution/preview is limited to the content types implemented by the app. No compiler/interpreter is bundled for every highlighted language.
- The iOS workflow files are workflow configuration; this Gradle project does not itself provide a native Xcode application project.

## License

See the `LICENSE` file when present in the repository.
