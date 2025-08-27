# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Flutter-based Virtual Makeup AR App that provides real-time augmented reality makeup try-on experiences. The app is currently in its initial phase with a basic Flutter template structure.

### Key Architecture Points

- **Framework**: Flutter (Dart) with SDK version ^3.10.0-75.1.beta
- **Target Platforms**: Cross-platform iOS and Android
- **Planned AR Integration**: ARKit (iOS) and ARCore (Android) with 2D fallbacks
- **Planned Architecture**: MVVM pattern for modularity (per PRD)
- **State Management**: Provider or Bloc pattern will be implemented
- **Backend**: Firebase/AWS planned for user authentication, data storage, and analytics

### Project Structure

- `lib/main.dart` - Main application entry point (currently default Flutter template)
- `android/` - Android-specific configuration and native code
- `ios/` - iOS-specific configuration and native code  
- `test/` - Widget and unit tests
- `PRD.md` - Comprehensive Product Requirements Document detailing all features

## Development Commands

### Building and Running
```bash
flutter run                    # Run on connected device/emulator
flutter run -d ios            # Run specifically on iOS simulator
flutter run -d android        # Run specifically on Android emulator
flutter build apk            # Build Android APK
flutter build ios            # Build iOS app
```

### Testing
```bash
flutter test                  # Run all tests
flutter test test/widget_test.dart  # Run specific test file
```

### Code Quality
```bash
flutter analyze              # Static analysis using analysis_options.yaml
flutter format .             # Format all Dart files
```

### Dependencies
```bash
flutter pub get              # Install dependencies
flutter pub upgrade          # Upgrade dependencies
flutter clean                # Clean build artifacts
```

## Key Development Features (Per PRD)

### Core Features to Implement
- **AR Makeup Try-On**: Real-time face tracking with virtual makeup application
- **Product Catalog**: Lazy-loaded carousel with filtering and search
- **Favorites Gallery**: Save and share makeup looks
- **E-Commerce Integration**: Direct links to brand stores
- **Navigation**: Bottom navigation with 5 tabs (Home, Try-On, Favorites, Shop, Profile)

### Technical Requirements
- Maintain 30 FPS for AR face tracking
- Support devices with iOS 14+ and Android 9+
- Implement fallback 2D rendering for non-AR devices
- Follow MVVM architecture pattern
- Ensure WCAG 2.1 accessibility compliance
- Implement comprehensive testing (80% unit test coverage target)

### Performance Considerations
- App launch time must be <2 seconds
- Implement lazy loading for product images
- Use local caching to reduce API calls
- Optimize AR rendering with GPU acceleration
- Compress images using WebP format

### Security & Privacy
- End-to-end encryption for user data
- GDPR, CCPA, and COPPA compliance
- OAuth 2.0 authentication
- Explicit user consent for face data storage

## Linting Configuration

The project uses `flutter_lints` package with standard Flutter linting rules configured in `analysis_options.yaml`. Run `flutter analyze` to check for code quality issues.