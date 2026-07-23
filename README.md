# Expensely - Track Every Expense. Understand Every Rupee.

A premium offline expense tracker for Android built with Flutter.

## Tagline
Track Every Expense. Understand Every Rupee.

## Features

- ✅ Offline-first architecture (no internet required)
- ✅ Clean Architecture with Repository pattern
- ✅ Riverpod state management
- ✅ GoRouter navigation
- ✅ Isar database for local storage
- ✅ Material Design 3 UI
- ✅ Dark/Light themes
- ✅ Comprehensive analytics with charts
- ✅ Backup & restore functionality
- ✅ PIN/Biometric lock security
- ✅ Export to PDF/CSV
- ✅ Receipt image attachment
- ✅ Advanced search & filters
- ✅ Accessibility support (WCAG 2.1 AA)
- ✅ Responsive layout (phone & tablet)

## Tech Stack

- **Framework:** Flutter 3.16+
- **State Management:** Riverpod 2.4+
- **Navigation:** GoRouter 12.0+
- **Database:** Isar 3.1+
- **Local Storage:** SharedPreferences
- **Charts:** fl_chart
- **UI:** Material Design 3, Google Fonts (Inter)
- **Security:** local_auth (biometric/PIN)
- **Export:** pdf, csv packages

## Getting Started

### Prerequisites
- Flutter SDK 3.16.0 or higher
- Dart SDK 3.2.0 or higher
- Android Studio / VS Code
- Android SDK (API 26+)

### Installation

1. Clone the repository
```bash
cd /workspace
flutter pub get
```

2. Generate code (if using code generation)
```bash
dart run build_runner build --delete-conflicting-outputs
```

3. Run the app
```bash
flutter run
```

### Build for Release

```bash
flutter build apk --release
# or for Play Store
flutter build appbundle --release
```

## Project Structure

```
lib/
├── core/                   # Core utilities, theme, constants
│   ├── constants/
│   ├── errors/
│   ├── extensions/
│   ├── theme/
│   ├── utils/
│   └── widgets/
├── features/               # Feature modules
│   ├── onboarding/
│   ├── dashboard/
│   ├── expenses/
│   ├── transactions/
│   ├── analytics/
│   ├── calendar/
│   ├── search/
│   ├── categories/
│   ├── reports/
│   ├── settings/
│   └── backup/
├── routing/                # Navigation configuration
├── services/               # Global services
├── models/                 # Data models
├── repositories/           # Repository implementations
├── providers/              # Riverpod providers
└── main.dart               # App entry point
```

## Documentation

- [Architecture](./ARCHITECTURE.md) - Detailed architecture documentation
- [Database](./DATABASE.md) - Database schema and migrations
- [Build Guide](./BUILD.md) - Build and release instructions

## Testing

```bash
# Run all tests
flutter test

# Run with coverage
flutter test --coverage

# Run specific test file
flutter test test/unit/expense_repository_test.dart
```

## Code Quality

- Clean Architecture principles
- SOLID design patterns
- Repository pattern for data access
- >80% test coverage target
- Comprehensive linting rules

## Contributing

1. Follow Clean Architecture principles
2. Write tests for new features
3. Maintain >80% code coverage
4. Follow existing code style
5. Document public APIs

## License

Proprietary - All rights reserved

## Support

For issues and questions, please open an issue on the repository.