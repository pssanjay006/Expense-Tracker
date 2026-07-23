# Expensely Build Guide

## Prerequisites

Before building Expensely, ensure you have the following installed:

### Required Software
- **Flutter SDK:** 3.16.0 or higher
- **Dart SDK:** 3.2.0 or higher
- **Android Studio:** Arctic Fox or later
- **Android SDK:** API 26 (Android 8.0) or higher
- **Java Development Kit (JDK):** 17 or higher

### Recommended Tools
- **VS Code** with Flutter/Dart extensions
- **Android Emulator** or physical Android device
- **Git** for version control

## Setup Instructions

### 1. Install Flutter

If you haven't installed Flutter yet:

```bash
# Download Flutter SDK from https://flutter.dev/docs/get-started/install
# Extract to your preferred location
export PATH="$PATH:/path/to/flutter/bin"

# Verify installation
flutter doctor
```

### 2. Clone the Repository

```bash
git clone <repository-url>
cd expensely
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Generate Code

If using code generation (Isar, Riverpod Generator):

```bash
dart run build_runner build --delete-conflicting-outputs
```

For watch mode during development:

```bash
dart run build_runner watch --delete-conflicting-outputs
```

### 5. Configure Android

#### Update Android Manifest

Ensure `android/app/src/main/AndroidManifest.xml` has required permissions:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    
    <!-- Permissions -->
    <uses-permission android:name="android.permission.CAMERA"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.USE_BIOMETRIC"/>
    <uses-permission android:name="android.permission.USE_FINGERPRINT"/>
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM"/>
    
    <application
        android:label="Expensely"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">
        
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:theme="@style/LaunchTheme"
            android:configChanges="orientation|keyboardHidden|keyboard|screenSize|smallestScreenSize|locale|layoutDirection|fontScale|screenLayout|density|uiMode"
            android:hardwareAccelerated="true"
            android:windowSoftInputMode="adjustResize">
            
            <meta-data
              android:name="io.flutter.embedding.android.NormalTheme"
              android:resource="@style/NormalTheme"
              />
            
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
        
        <!-- Don't delete the meta-data below -->
        <meta-data
            android:name="flutterEmbedding"
            android:value="2" />
    </application>
</manifest>
```

#### Update build.gradle

In `android/app/build.gradle`:

```gradle
def localProperties = new Properties()
def localPropertiesFile = rootProject.file('local.properties')
if (localPropertiesFile.exists()) {
    localPropertiesFile.withReader('UTF-8') { reader ->
        localProperties.load(reader)
    }
}

def flutterRoot = localProperties.getProperty('flutter.sdk')
if (flutterRoot == null) {
    throw new GradleException("Flutter SDK not found. Define location with flutter.sdk in the local.properties file.")
}

def flutterVersionCode = localProperties.getProperty('flutter.versionCode')
if (flutterVersionCode == null) {
    flutterVersionCode = '1'
}

def flutterVersionName = localProperties.getProperty('flutter.versionName')
if (flutterVersionName == null) {
    flutterVersionName = '1.0'
}

apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'
apply from: "$flutterRoot/packages/flutter_tools/gradle/flutter.gradle"

android {
    namespace "com.expensely.expensely"
    compileSdkVersion 34
    ndkVersion flutter.ndkVersion

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = '17'
    }

    sourceSets {
        main.java.srcDirs += 'src/main/kotlin'
    }

    defaultConfig {
        applicationId "com.expensely.expensely"
        minSdkVersion 26
        targetSdkVersion 34
        versionCode flutterVersionCode.toInteger()
        versionName flutterVersionName
        multiDexEnabled true
    }

    buildTypes {
        release {
            signingConfig signingConfigs.debug
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}

flutter {
    source '../..'
}

dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
}
```

### 6. Run the App

#### Debug Mode

```bash
flutter run
```

#### Release Mode

```bash
flutter run --release
```

#### Profile Mode (for performance testing)

```bash
flutter run --profile
```

## Building for Release

### APK Build

```bash
# Debug APK
flutter build apk --debug

# Release APK
flutter build apk --release

# Split per ABI (smaller APKs)
flutter build apk --split-per-abi
```

Output location: `build/app/outputs/flutter-apk/`

### App Bundle (for Play Store)

```bash
flutter build appbundle --release
```

Output location: `build/app/outputs/bundle/release/`

### Signing Configuration

For release builds, create `android/key.properties`:

```properties
storePassword=<your-store-password>
keyPassword=<your-key-password>
keyAlias=<your-key-alias>
storeFile=<path-to-keystore-file>
```

Update `android/app/build.gradle`:

```gradle
android {
    ...
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

Generate keystore:

```bash
keytool -genkey -v -keystore ~/expensely-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias expensely
```

## Testing

### Run All Tests

```bash
flutter test
```

### Run with Coverage

```bash
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html
```

### Run Specific Test File

```bash
flutter test test/unit/expense_repository_test.dart
```

### Run Integration Tests

```bash
flutter test integration_tests/app_test.dart
```

Or with a device:

```bash
flutter test integration_tests/app_test.dart -d <device-id>
```

## Code Quality

### Analyze Code

```bash
flutter analyze
```

### Fix Linting Issues

```bash
dart fix --apply
```

### Format Code

```bash
dart format lib/
```

## Performance Optimization

### Enable Impeller (Android 10+)

Add to `AndroidManifest.xml`:

```xml
<meta-data
    android:name="io.flutter.embedding.android.EnableImpeller"
    android:value="true" />
```

### Build Size Optimization

In `android/app/build.gradle`:

```gradle
android {
    ...
    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

Create `android/app/proguard-rules.pro`:

```proguard
# Flutter
-keep class io.flutter.** { *; }
-dontwarn io.flutter.**

# Isar
-keep class com.example.isar.** { *; }

# Keep model classes
-keep class * extends @com.example.isar.Collection { *; }
```

## Troubleshooting

### Common Issues

#### 1. Build Fails with "SDK Not Found"

```bash
flutter config --android-sdk /path/to/android/sdk
flutter doctor
```

#### 2. Gradle Build Fails

Clean and rebuild:

```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter build apk
```

#### 3. Out of Memory During Build

Increase Gradle heap size in `android/gradle.properties`:

```properties
org.gradle.jvmargs=-Xmx4G
```

#### 4. Slow First Build

First build downloads dependencies. Subsequent builds are faster.

#### 5. Hot Reload Not Working

Restart app:

```bash
flutter run
```

Or restart Flutter daemon:

```bash
flutter doctor -v
```

## Deployment

### Google Play Store

1. Create signed app bundle
2. Create developer account ($25 one-time fee)
3. Create new app in Play Console
4. Upload app bundle
5. Fill store listing
6. Submit for review

### Internal Testing

```bash
flutter build appbundle --release
```

Upload to Play Console > Internal Testing track.

### APK Distribution

For direct distribution:

```bash
flutter build apk --release --split-per-abi
```

Distribute APKs via:
- Firebase App Distribution
- Direct download link
- Enterprise MDM solution

## Continuous Integration

### GitHub Actions Example

Create `.github/workflows/build.yml`:

```yaml
name: Build and Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.16.0'
      
      - name: Install dependencies
        run: flutter pub get
      
      - name: Analyze code
        run: flutter analyze
      
      - name: Run tests
        run: flutter test
      
      - name: Build APK
        run: flutter build apk --release
      
      - name: Upload APK
        uses: actions/upload-artifact@v3
        with:
          name: app-release.apk
          path: build/app/outputs/flutter-apk/app-release.apk
```

## Environment Variables

Create `.env` file for environment-specific configuration:

```env
APP_NAME=Expensely
APP_VERSION=1.0.0
API_BASE_URL=https://api.example.com
ENABLE_ANALYTICS=true
```

Use `flutter_dotenv` package to load:

```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

await dotenv.load(fileName: ".env");
final appName = dotenv.env['APP_NAME'];
```

## Version Management

Follow semantic versioning:

```yaml
version: 1.2.3+4
# Major.Minor.Patch+BuildNumber
```

Update before each release:

```bash
# Update pubspec.yaml
# Then build with new version
flutter build appbundle --release
```

## Monitoring

### Crashlytics Integration

Add to `pubspec.yaml`:

```yaml
dependencies:
  firebase_core: ^2.24.0
  firebase_crashlytics: ^3.4.0
```

Initialize in `main.dart`:

```dart
await Firebase.initializeApp();
FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;
```

### Analytics

For usage analytics (privacy-compliant, offline-first):

```dart
// Track screen views locally
class AnalyticsService {
  final Map<String, int> _screenViews = {};
  
  void trackScreen(String screenName) {
    _screenViews[screenName] = (_screenViews[screenName] ?? 0) + 1;
    // Store locally or export with backup
  }
}
```

## Support

For build issues:

1. Check Flutter documentation: https://flutter.dev/docs
2. Search GitHub issues
3. Ask on Flutter Discord or Stack Overflow
4. Contact project maintainers

## Changelog

See CHANGELOG.md for version history and migration notes.

## License

Proprietary - All rights reserved.
