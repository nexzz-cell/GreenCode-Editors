# GreenCode Editors

Android-first code editor built with Kotlin and Java, with a Java Swing desktop companion.

## Project structure

```text
app/                 Android application
  src/main/java/     Kotlin and Java application source
  src/main/assets/   Starter project templates
  src/main/res/      Layouts, menus, icons, themes and resources
builder/             Shared builder blueprint JSON files
desktop/             Java Swing desktop companion
.github/workflows/   Android, desktop, iOS and CI workflows
docs/                Builder and platform documentation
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
