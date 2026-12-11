# GreenCode Editors

**Android-first code editor built with Kotlin and Java**, with a companion desktop editor and a project Builder workspace.

GreenCode Editors (alternate label: **GreenCode Studio**) uses dark charcoal/black editor surfaces with deep forest-green accents. The Android app is the primary product in this repository.

## Highlights & benefits

- **Edit many languages in one place** — syntax highlighting for Python, HTML (including embedded CSS/JS), CSS, JavaScript, TypeScript, Java, Kotlin, JSON, XML, Markdown, C-family, Go, Rust, PHP, Shell, YAML/config, SQL and plain text.
- **Organize projects** — project/file explorer, starter project, editor tabs, project-wide search, find and replace.
- **Work comfortably** — undo/redo, save and auto-save, auto-indent, and a symbol-keys row for common coding characters.
- **Preview or validate supported files** — run/preview HTML, JavaScript, CSS and Markdown; validate JSON and XML with useful error feedback.
- **Prepare build pipelines** — edit and validate Android, iOS and PC/laptop JSON blueprints, generate matching GitHub Actions workflows, and export a project ZIP.
- **Navigate quickly** — Home, Editor, Tools and Settings sections, swipe navigation, page transitions and press animations.
- **Useful app actions** — support channel, rate, share, Builder, export, limits, updates, source and About menu entries.
- **Consistent visual assets** — adaptive launcher icon and icons for app actions.

> Important: syntax highlighting and editing are available for more languages than the app can execute. See [Runtime limitations](#runtime-limitations).

## Screens and capabilities

### Editor
- Project explorer and starter files.
- Multiple open-file tabs.
- Find/replace and project-wide search.
- Undo/redo, save/auto-save and automatic indentation.
- Syntax highlighting and symbol shortcut row.

### Run and preview
- HTML: live preview; sibling CSS/JS files can load, subject to the app's project file access limits.
- JavaScript: executes in a WebView sandbox and displays `console.log` output and errors.
- CSS: applies styles to a sample page.
- Markdown: rendered preview.
- JSON: strict validation with error position.
- XML: well-formedness validation with line and column information.

### Builder workspace
The in-app Builder works with repository blueprints:
- `builder/builder-app-android.json`
- `builder/builder-app-ios.json`
- `builder/builder-app-pc-laptop-computer.json` (also available as `builder-app-pc.json`)

It can edit and validate these JSON blueprints, generate the corresponding GitHub Actions workflow files, and export the project as a ZIP. The shared blueprint and workflow templates are copied into the Android app assets during the build.

## Repository structure

```text
app/                         Android application (Kotlin + Java)
  src/main/java/              Editor, UI, data, model and utility source
  src/main/assets/starter/    Starter project copied on first launch
  src/main/res/               Layouts, menus, icons, colors and themes
builder/                      Android, iOS and PC build blueprints
desktop/                      Small Java Swing companion editor
ios/                          iOS notes; no Xcode project is included
.github/workflows/             Android, iOS, iOS release, desktop and CI workflows
docs/                          Builder documentation, limitations and app icon assets
gradle/wrapper/                Gradle wrapper
```

## Requirements

### Android app
- JDK 17
- Android SDK Platform 35
- Android Gradle Plugin 8.7.3
- Gradle wrapper 8.9
- Minimum Android version: Android 8.0 (API 26)
- Compile/target SDK: 35

Application ID: `com.greencode.editors`  
Current source version: `1.0.0`

### Desktop companion
- JDK 17 or newer

## Build from source

Clone the repository:

```bash
git clone https://github.com/nexzz-cell/GreenCode-Editors.git
cd GreenCode-Editors
```

### Build Android debug APK

On Linux/macOS:

```bash
chmod +x gradlew
./gradlew :app:assembleDebug
```

On Windows:

```bat
gradlew.bat :app:assembleDebug
```

The APK is generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

The debug build uses the application ID suffix `.debug`.

### Build the desktop companion JAR

```bash
./gradlew :desktop:jar
```

On Windows:

```bat
gradlew.bat :desktop:jar
```

Output:

```text
desktop/build/libs/desktop.jar
```

### Run CI builds with GitHub Actions

The repository includes these workflows:

| Workflow | Purpose |
|---|---|
| `.github/workflows/android.yml` | Build Android APK |
| `.github/workflows/desktop.yml` | Build desktop packages |
| `.github/workflows/ci.yml` | Validate blueprints/workflows and run Android lint |
| `.github/workflows/ios.yml` | iOS workflow scaffold |
| `.github/workflows/ios-release.yml` | iOS release workflow scaffold |

Push changes to GitHub to trigger the configured workflows. To publish a release, push a version tag such as:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The release workflow is configured to attach Android APK and desktop packages to a GitHub release.

### Optional signing secrets

Android release signing can use these GitHub Actions secrets:

- `GC_KEYSTORE_BASE64`
- `GC_KEYSTORE_PASSWORD`
- `GC_KEY_ALIAS`
- `GC_KEY_PASSWORD`

iOS signing workflow variables/secrets:

- `IOS_CERT_P12_BASE64`
- `IOS_CERT_PASSWORD`
- `IOS_PROVISION_PROFILE_BASE64`
- `IOS_TEAM_ID`

These are optional for the source/debug build. Configure them only when preparing signed releases.

## Runtime limitations

GreenCode Editors is a code editor, not a bundled compiler toolchain for every language.

| Language/file | Supported action |
|---|---|
| HTML | Live WebView preview |
| JavaScript | WebView sandbox execution |
| CSS | Preview against a sample page |
| Markdown | Rendered preview |
| JSON | Validation |
| XML | Well-formedness validation |
| Python, Java, Kotlin, TypeScript, C/C++, Go, Rust, PHP, Shell, SQL | Edit, highlight, search and save; execution is not bundled |

Python, Java, Kotlin and the other listed languages are not executed because their interpreters/compilers are not included. Arbitrary shell command execution is not provided.

Other constraints:
- Files are UTF-8 text, up to 2 MB; binary files are refused.
- Regex-based syntax highlighting is approximate and switches off above 300,000 characters.
- Projects are stored in app-private storage and are removed when the app is uninstalled. Export the project as ZIP to back it up.
- A phone cannot run the Android SDK/Gradle, Xcode or desktop `jpackage` build toolchain. The Builder prepares project files and workflows; compilation and packaging happen on the configured GitHub runners.
- The iOS directory does not contain an Xcode project. The iOS workflows look for `ios/GreenCodeEditors.xcodeproj` and a `GreenCodeEditors` scheme; until those are added, they skip the actual iOS build.

More details: [docs/LIMITATIONS.md](docs/LIMITATIONS.md) and [docs/BUILDERS.md](docs/BUILDERS.md).

## Before publishing

Update these values in `app/src/main/res/values/strings.xml` for your own release:

- `support_channel_url`
- `github_url`
- `feedback_email`

## License

MIT — see [LICENSE](LICENSE).
