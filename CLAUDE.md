# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**force_update_helper** is a Flutter package that provides a remotely-controlled force update mechanism for mobile apps (iOS and Android only). Unlike packages that check app store APIs directly, this package allows you to control the required app version from your own backend or Firebase Remote Config, giving you precise control over when to force updates.

**Current version**: 0.2.0

## Architecture

The package consists of two core classes in `lib/src/`:

### ForceUpdateClient (`force_update_client.dart`)

Handles the version checking logic:
- Fetches required version from a remote source (API endpoint, Firebase Remote Config, etc.)
- Compares versions using semver (via `pub_semver` package)
- Gets current app version from `package_info_plus`
- **Code Push Support**: Optional `fetchCurrentPatchVersion` callback allows integration with solutions like Shorebird that provide over-the-air updates
- **Version Parsing**: Handles Android flavor suffixes (e.g., `1.2.3-dev`) by extracting only the `X.Y.Z` portion via regex: `RegExp(r'\d+\.\d+\.\d+').matchAsPrefix(currentVersion)`
- **Platform-specific Store URLs**:
  - iOS: Requires `iosAppStoreId` parameter (found in App Store Connect URL)
  - Android: Auto-generates Play Store URL from package name
  - **Huawei/HarmonyOS**: Detects devices without Google Mobile Services and uses AppGallery URL (`appmarket://details?id=...`)
- The `isHuaweiOrHarmonyWithoutGMS()` method checks device brand/manufacturer and GMS availability using `device_info_plus` and `google_api_availability`

### ForceUpdateWidget (`force_update_widget.dart`)

Manages the UI lifecycle and alert display:
- Extends `StatefulWidget` and implements `WidgetsBindingObserver` to monitor app lifecycle
- **Alert Triggers**:
  - Cold boot: `initState()` calls `_checkIfAppUpdateIsNeeded()`
  - App resume: `didChangeAppLifecycleState()` detects `AppLifecycleState.resumed`
- **Alert Logic**:
  - Only shows one alert at a time (tracked via `_isAlertVisible` flag)
  - If `allowCancel` is false and user presses Android back button (returns `null`), shows alert again recursively
  - Delegates UI rendering to parent via `showForceUpdateAlert` callback (for custom localization/styling)
  - Uses a `navigatorKey` to show dialogs even when context is not readily available
- Provides exception handling via optional `onException` callback

### Key Dependencies

- `package_info_plus`: Get current app version and package name
- `pub_semver`: Parse and compare semantic versions
- `device_info_plus`: Detect Huawei/HarmonyOS devices
- `google_api_availability`: Check for Google Mobile Services on Android

## Development Commands

### Package Development

```bash
# Get dependencies
flutter pub get

# Run static analysis
flutter analyze

# Format code
dart format .

# Publish dry run (check what would be published)
flutter pub publish --dry-run
```

### Example App

The `example/` folder contains a working Flutter app that demonstrates the package:

```bash
# Navigate to example
cd example

# Get dependencies
flutter pub get

# Run on connected device/emulator
flutter run

# Run with custom App Store ID
flutter run --dart-define=APP_STORE_ID=your_app_store_id
```

The example app uses a `RemoteConfigGistClient` (in `example/lib/src/remote_config_gist_client.dart`) to fetch version info from a GitHub Gist. See the README for the expected JSON format.

### Example Server (Dart Shelf)

The `example_server_dart_shelf/` folder contains a backend server implementation:

```bash
# Navigate to server folder
cd example_server_dart_shelf

# Get dependencies
dart pub get

# Run server locally (listens on 0.0.0.0:8080)
dart run lib/server.dart

# Test the endpoint
curl http://0.0.0.0:8080/required_version
```

This demonstrates how to implement a `required_version` endpoint that Flutter apps can call.

## Important Implementation Notes

### iOS App Store ID

The `iosAppStoreId` is **critical** for iOS functionality:
- Found in App Store Connect URL after creating your app
- Should be stored as an environment variable and passed via `--dart-define`
- Read in code with `String.fromEnvironment('APP_STORE_ID')`
- Without this, force update will not work on iOS

### Android URL Launcher Configuration

Apps using `url_launcher` to open store URLs must add query intents to `AndroidManifest.xml`:

```xml
<queries>
    <intent>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https"/>
    </intent>
</queries>
```

### Version Comparison Behavior

- Only enforces updates on iOS and Android (web and desktop return `false`)
- Empty `requiredVersion` from remote config is ignored (no update enforced)
- Uses semver comparison: `parsedCurrentVersion < parsedRequiredVersion`
- Android versions may include flavor suffixes that are stripped before comparison

### Testing Huawei/HarmonyOS Support

The `isHuaweiOrHarmonyWithoutGMS()` method detects:
- Brand/manufacturer contains "huawei" (case-insensitive)
- HarmonyOS detection via SDK int == 0 or version release contains "harmony"
- Absence of Google Play Services

## Code Style

- Follows `package:flutter_lints/flutter.yaml` rules (see `analysis_options.yaml`)
- Uses `dart format` for formatting
- Log messages use `dart:developer` log function with `name: 'Force Update'`
