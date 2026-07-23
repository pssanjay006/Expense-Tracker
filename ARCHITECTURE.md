# Expensely Architecture Documentation

## Overview

Expensely follows **Clean Architecture** principles with a **Repository Pattern** to ensure separation of concerns, testability, and maintainability.

## Architecture Layers

```
┌─────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                     │
│  (UI, Widgets, Screens, State Management - Riverpod)    │
├─────────────────────────────────────────────────────────┤
│                    DOMAIN LAYER                          │
│        (Business Logic, Use Cases, Entities)             │
├─────────────────────────────────────────────────────────┤
│                     DATA LAYER                           │
│    (Repositories, Data Sources, Models, Database)        │
└─────────────────────────────────────────────────────────┘
```

### 1. Presentation Layer

**Responsibility:** UI rendering, user interactions, state management

**Components:**
- **Screens/Pages:** Full-screen UI components
- **Widgets:** Reusable UI components
- **Providers:** Riverpod state management
- **Navigation:** GoRouter configuration

**Key Principles:**
- No business logic in UI components
- State managed through Riverpod providers
- Navigation handled by GoRouter
- Theme system using Material Design 3

**Example Structure:**
```
features/dashboard/
├── presentation/
│   ├── dashboard_screen.dart
│   ├── widgets/
│   │   ├── spending_summary_card.dart
│   │   ├── recent_transactions_list.dart
│   │   └── ai_insight_card.dart
│   └── providers/
│       ├── dashboard_provider.dart
│       └── spending_stats_provider.dart
```

### 2. Domain Layer

**Responsibility:** Business logic, use cases, enterprise rules

**Components:**
- **Entities:** Core business objects
- **Use Cases:** Single responsibility business operations
- **Repository Interfaces:** Abstract contracts for data access
- **Value Objects:** Immutable domain objects

**Key Principles:**
- Pure Dart (no Flutter dependencies)
- Framework independent
- Contains all business rules
- Easy to test

**Example:**
```dart
// Entity
class Expense {
  final String id;
  final double amount;
  final String merchant;
  final Category category;
  final DateTime date;
  // ...
}

// Use Case
class AddExpenseUseCase {
  final ExpenseRepository _repository;
  
  Future<Either<Failure, Expense>> execute(AddExpenseParams params);
}

// Repository Interface
abstract class ExpenseRepository {
  Future<Either<Failure, Expense>> addExpense(Expense expense);
  Future<Either<Failure, List<Expense>>> getAllExpenses();
  // ...
}
```

### 3. Data Layer

**Responsibility:** Data management, persistence, external sources

**Components:**
- **Repository Implementations:** Concrete implementations of domain interfaces
- **Data Sources:** Local database, shared preferences, file system
- **Models:** Serializable data transfer objects
- **Mappers:** Convert between models and entities

**Key Principles:**
- Implements repository interfaces from domain layer
- Handles data serialization/deserialization
- Manages database operations
- Caches data when appropriate

**Example:**
```dart
// Model (DTO)
@collection
class ExpenseModel {
  @Id()
  String id;
  double amount;
  String merchant;
  // ...
}

// Repository Implementation
class ExpenseRepositoryImpl implements ExpenseRepository {
  final ExpenseLocalDataSource _localDataSource;
  
  @override
  Future<Either<Failure, Expense>> addExpense(Expense expense) async {
    try {
      final model = ExpenseMapper.toModel(expense);
      final saved = await _localDataSource.insert(model);
      return Right(ExpenseMapper.toEntity(saved));
    } catch (e) {
      return Left(DatabaseFailure(e.toString()));
    }
  }
}
```

## Folder Structure

```
lib/
├── core/                           # Core utilities shared across features
│   ├── constants/                  # App-wide constants
│   │   ├── app_constants.dart      # App name, version, etc.
│   │   ├── asset_constants.dart    # Asset paths
│   │   └── db_constants.dart       # Database constants
│   ├── errors/                     # Error handling
│   │   ├── exceptions.dart         # Custom exceptions
│   │   └── failures.dart           # Failure classes for Either type
│   ├── extensions/                 # Dart extensions
│   │   ├── context_extensions.dart # BuildContext extensions
│   │   ├── date_extensions.dart    # DateTime extensions
│   │   ├── num_extensions.dart     # Number/currency extensions
│   │   └── string_extensions.dart  # String extensions
│   ├── theme/                      # Theme configuration
│   │   ├── app_theme.dart          # Main theme setup
│   │   ├── app_colors.dart         # Color palette
│   │   ├── app_typography.dart     # Typography system
│   │   └── app_dimensions.dart     # Spacing, radius, shadows
│   ├── utils/                      # Utility functions
│   │   ├── date_utils.dart         # Date formatting/manipulation
│   │   ├── currency_utils.dart     # Currency formatting
│   │   ├── validation_utils.dart   # Input validation
│   │   └── file_utils.dart         # File operations
│   └── widgets/                    # Core reusable widgets
│       ├── buttons/                # Button variants
│       ├── cards/                  # Card variants
│       ├── inputs/                 # Input field variants
│       ├── charts/                 # Chart wrappers
│       └── common/                 # Common UI components
│
├── features/                       # Feature modules (feature-first)
│   ├── onboarding/                 # Onboarding feature
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   └── onboarding_local_datasource.dart
│   │   │   ├── models/
│   │   │   │   └── onboarding_model.dart
│   │   │   └── repositories/
│   │   │       └── onboarding_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── onboarding_status.dart
│   │   │   ├── repositories/
│   │   │   │   └── onboarding_repository.dart
│   │   │   └── usecases/
│   │   │       ├── complete_onboarding.dart
│   │   │       └── is_onboarding_complete.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── onboarding_screen.dart
│   │       ├── widgets/
│   │       │   ├── onboarding_page.dart
│   │       │   └── page_indicator.dart
│   │       └── providers/
│   │           └── onboarding_provider.dart
│   │
│   ├── dashboard/                  # Home dashboard feature
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   ├── models/
│   │   │   └── repositories/
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   ├── repositories/
│   │   │   └── usecases/
│   │   │       ├── get_today_spending.dart
│   │   │       ├── get_weekly_spending.dart
│   │   │       ├── get_monthly_spending.dart
│   │   │       └── get_dashboard_stats.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── dashboard_screen.dart
│   │       ├── widgets/
│   │       │   ├── spending_summary_card.dart
│   │       │   ├── spending_mini_chart.dart
│   │       │   ├── recent_transactions_list.dart
│   │       │   ├── top_category_card.dart
│   │       │   ├── ai_insight_card.dart
│   │       │   └── quick_actions_row.dart
│   │       └── providers/
│   │           ├── dashboard_provider.dart
│   │           └── spending_stats_provider.dart
│   │
│   ├── expenses/                   # Expense CRUD operations
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   └── expense_local_datasource.dart
│   │   │   ├── models/
│   │   │   │   └── expense_model.dart
│   │   │   └── repositories/
│   │   │       └── expense_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── expense.dart
│   │   │   ├── repositories/
│   │   │   │   └── expense_repository.dart
│   │   │   └── usecases/
│   │   │       ├── add_expense.dart
│   │   │       ├── update_expense.dart
│   │   │       ├── delete_expense.dart
│   │   │       ├── get_expense_by_id.dart
│   │   │       ├── duplicate_expense.dart
│   │   │       └── toggle_favorite.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   ├── add_expense_screen.dart
│   │       │   └── expense_details_screen.dart
│   │       ├── widgets/
│   │       │   ├── expense_form.dart
│   │       │   ├── amount_input.dart
│   │       │   ├── category_selector.dart
│   │       │   ├── payment_method_selector.dart
│   │       │   ├── receipt_image_picker.dart
│   │       │   ├── date_time_picker.dart
│   │       │   └── favorite_button.dart
│   │       └── providers/
│   │           ├── expense_form_provider.dart
│   │           └── expense_detail_provider.dart
│   │
│   ├── transactions/               # Transaction list & details
│   │   ├── data/
│   │   ├── domain/
│   │   │   └── usecases/
│   │   │       ├── get_transactions.dart
│   │   │       ├── search_transactions.dart
│   │   │       ├── filter_transactions.dart
│   │   │       └── sort_transactions.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── transactions_screen.dart
│   │       ├── widgets/
│   │       │   ├── transaction_timeline.dart
│   │       │   ├── transaction_tile.dart
│   │       │   ├── sticky_date_header.dart
│   │       │   ├── transaction_filters.dart
│   │       │   └── swipe_to_action.dart
│   │       └── providers/
│   │           └── transactions_provider.dart
│   │
│   ├── analytics/                  # Charts & insights
│   │   ├── data/
│   │   ├── domain/
│   │   │   └── usecases/
│   │   │       ├── get_category_breakdown.dart
│   │   │       ├── get_spending_trend.dart
│   │   │       ├── get_payment_method_analysis.dart
│   │   │       └── generate_insights.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── analytics_screen.dart
│   │       ├── widgets/
│   │       │   ├── pie_chart_card.dart
│   │       │   ├── bar_chart_card.dart
│   │       │   ├── line_chart_card.dart
│   │       │   ├── heatmap_calendar.dart
│   │       │   ├── stats_grid.dart
│   │       │   └── insight_list.dart
│   │       └── providers/
│   │           └── analytics_provider.dart
│   │
│   ├── calendar/                   # Calendar view
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── calendar_screen.dart
│   │       └── widgets/
│   │           └── month_calendar.dart
│   │
│   ├── search/                     # Search functionality
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── search_screen.dart
│   │       └── widgets/
│   │           └── search_results.dart
│   │
│   ├── categories/                 # Category management
│   │   ├── data/
│   │   ├── domain/
│   │   │   └── usecases/
│   │   │       ├── get_categories.dart
│   │   │       ├── add_category.dart
│   │   │       ├── update_category.dart
│   │   │       └── delete_category.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── categories_screen.dart
│   │       └── widgets/
│   │           └── category_tile.dart
│   │
│   ├── reports/                    # Reports generation
│   │   ├── data/
│   │   ├── domain/
│   │   │   └── usecases/
│   │   │       ├── generate_report.dart
│   │   │       ├── export_to_pdf.dart
│   │   │       └── export_to_csv.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── reports_screen.dart
│   │       └── widgets/
│   │           └── report_preview.dart
│   │
│   ├── settings/                   # App settings
│   │   ├── data/
│   │   ├── domain/
│   │   │   └── usecases/
│   │   │       ├── get_settings.dart
│   │   │       ├── update_setting.dart
│   │   │       ├── set_theme.dart
│   │   │       ├── set_currency.dart
│   │   │       └── setup_pin_lock.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── settings_screen.dart
│   │       └── widgets/
│   │           ├── setting_tile.dart
│   │           ├── theme_switcher.dart
│   │           └── currency_selector.dart
│   │
│   └── backup/                     # Backup & restore
│       ├── data/
│       ├── domain/
│       │   └── usecases/
│       │       ├── backup_data.dart
│       │       └── restore_data.dart
│       └── presentation/
│           ├── screens/
│           │   └── backup_screen.dart
│           └── widgets/
│               └── backup_progress.dart
│
├── routing/                        # Navigation configuration
│   ├── app_router.dart             # GoRouter setup
│   ├── route_names.dart            # Route name constants
│   └── route_guards.dart           # Authentication guards
│
├── services/                       # Global services
│   ├── database/                   # Database service
│   │   └── database_service.dart
│   ├── notification/               # Notification service
│   │   └── notification_service.dart
│   ├── security/                   # Security service (PIN, biometric)
│   │   └── security_service.dart
│   └── export/                     # Export service (PDF, CSV)
│       └── export_service.dart
│
├── models/                         # Shared data models
│   └── index.dart
│
├── repositories/                   # Shared repository implementations
│   └── index.dart
│
├── providers/                      # Shared Riverpod providers
│   ├── theme_provider.dart
│   ├── currency_provider.dart
│   └── app_providers.dart
│
└── main.dart                       # App entry point
```

## State Management Strategy

### Riverpod Provider Types

1. **Provider** - For simple state (settings, theme)
2. **StateProvider** - For mutable state (form inputs)
3. **StateNotifierProvider** - For complex state with methods
4. **AsyncNotifierProvider** - For async operations (API calls, DB queries)
5. **FutureProvider** - For one-time async operations

### Provider Organization

```
providers/
├── theme_provider.dart             # Light/Dark mode
├── currency_provider.dart          # Selected currency
├── language_provider.dart          # Selected language
└── app_providers.dart              # App-level providers

features/[feature]/presentation/providers/
├── [feature]_provider.dart         # Main feature state
└── [specific]_provider.dart        # Specific sub-states
```

### Example Provider

```dart
// features/expenses/presentation/providers/expense_form_provider.dart

import 'package:flutter_riverpod/flutter_riverpod.dart';

class ExpenseFormState {
  final double? amount;
  final String merchant;
  final String? categoryId;
  final String paymentMethod;
  final String notes;
  final String? imagePath;
  final DateTime date;
  final TimeOfDay time;
  final bool isLoading;
  final String? error;

  const ExpenseFormState({
    this.amount,
    this.merchant = '',
    this.categoryId,
    this.paymentMethod = 'cash',
    this.notes = '',
    this.imagePath,
    required this.date,
    required this.time,
    this.isLoading = false,
    this.error,
  });

  ExpenseFormState copyWith({...}) => ...
}

class ExpenseFormNotifier extends StateNotifier<ExpenseFormState> {
  ExpenseFormNotifier() : super(const ExpenseFormState(
    date: DateTime.now(),
    time: TimeOfDay.now(),
  ));

  void updateAmount(double amount) => state = state.copyWith(amount: amount);
  void updateMerchant(String merchant) => state = state.copyWith(merchant: merchant);
  // ... other methods
  
  Future<void> submit() async {
    state = state.copyWith(isLoading: true, error: null);
    // Submit logic
  }
}

final expenseFormProvider = StateNotifierProvider<ExpenseFormNotifier, ExpenseFormState>(
  (ref) => ExpenseFormNotifier(),
);
```

## Navigation Flow

### GoRouter Configuration

```dart
final GoRouter router = GoRouter(
  initialLocation: '/splash',
  routes: [
    GoRoute(
      path: '/splash',
      name: RouteNames.splash,
      builder: (context, state) => SplashPage(),
    ),
    GoRoute(
      path: '/onboarding',
      name: RouteNames.onboarding,
      builder: (context, state) => OnboardingPage(),
    ),
    ShellRoute(
      builder: (context, state, child) => MainShell(child),
      routes: [
        GoRoute(
          path: '/dashboard',
          name: RouteNames.dashboard,
          builder: (context, state) => DashboardPage(),
        ),
        GoRoute(
          path: '/transactions',
          name: RouteNames.transactions,
          builder: (context, state) => TransactionsPage(),
        ),
        GoRoute(
          path: '/analytics',
          name: RouteNames.analytics,
          builder: (context, state) => AnalyticsPage(),
        ),
        GoRoute(
          path: '/settings',
          name: RouteNames.settings,
          builder: (context, state) => SettingsPage(),
        ),
      ],
    ),
    GoRoute(
      path: '/add-expense',
      name: RouteNames.addExpense,
      builder: (context, state) => AddExpensePage(),
    ),
    GoRoute(
      path: '/expense/:id',
      name: RouteNames.expenseDetail,
      builder: (context, state) => ExpenseDetailPage(id: state.pathParameters['id']!),
    ),
    // ... more routes
  ],
);
```

### Route Names

```dart
class RouteNames {
  static const splash = 'splash';
  static const onboarding = 'onboarding';
  static const dashboard = 'dashboard';
  static const transactions = 'transactions';
  static const analytics = 'analytics';
  static const calendar = 'calendar';
  static const search = 'search';
  static const categories = 'categories';
  static const reports = 'reports';
  static const settings = 'settings';
  static const backup = 'backup';
  static const addExpense = 'add-expense';
  static const expenseDetail = 'expense-detail';
  static const editExpense = 'edit-expense';
}
```

## Dependency Injection

Riverpod handles dependency injection natively. Services are provided at the app level:

```dart
// providers/app_providers.dart

final databaseServiceProvider = Provider<DatabaseService>((ref) {
  return DatabaseService();
});

final notificationServiceProvider = Provider<NotificationService>((ref) {
  return NotificationService();
});

final securityServiceProvider = Provider<SecurityService>((ref) {
  return SecurityService();
});

final expenseRepositoryProvider = Provider<ExpenseRepository>((ref) {
  final dataSource = ref.watch(expenseLocalDataSourceProvider);
  return ExpenseRepositoryImpl(dataSource);
});
```

## Error Handling Strategy

### Failures

```dart
// core/errors/failures.dart

abstract class Failure {
  final String message;
  const Failure(this.message);
}

class DatabaseFailure extends Failure {
  const DatabaseFailure(super.message);
}

class ValidationFailure extends Failure {
  const ValidationFailure(super.message);
}

class FileOperationFailure extends Failure {
  const FileOperationFailure(super.message);
}
```

### Either Type

Using `dartz` package for functional error handling:

```dart
Future<Either<Failure, Expense>> addExpense(Expense expense) async {
  try {
    // Success
    return Right(expense);
  } catch (e) {
    // Failure
    return Left(DatabaseFailure(e.toString()));
  }
}
```

### Error Widgets

```dart
// core/widgets/common/error_widget.dart

class ErrorWidget extends StatelessWidget {
  final String message;
  final VoidCallback? onRetry;

  const ErrorWidget({required this.message, this.onRetry});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(Icons.error_outline, size: 48, color: Colors.red),
          SizedBox(height: 16),
          Text(message),
          if (onRetry != null)
            ElevatedButton(onPressed: onRetry, child: Text('Retry')),
        ],
      ),
    );
  }
}
```

## Testing Strategy

### Unit Tests

Test use cases, repositories, and utilities:

```dart
// test/unit/usecases/add_expense_test.dart

void main() {
  late AddExpenseUseCase useCase;
  late MockExpenseRepository mockRepository;

  setUp(() {
    mockRepository = MockExpenseRepository();
    useCase = AddExpenseUseCase(mockRepository);
  });

  test('should add expense successfully', () async {
    // Arrange
    when(mockRepository.addExpense(any))
      .thenAnswer((_) async => Right(testExpense));
    
    // Act
    final result = await useCase.execute(params);
    
    // Assert
    expect(result.isRight(), true);
    verify(mockRepository.addExpense(any)).called(1);
  });
}
```

### Widget Tests

Test individual widgets:

```dart
// test/widget/expense_tile_test.dart

void main() {
  testWidgets('should display expense amount and merchant', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        child: MaterialApp(
          home: ExpenseTile(expense: testExpense),
        ),
      ),
    );

    expect(find.text('₹500'), findsOneWidget);
    expect(find.text('Restaurant'), findsOneWidget);
  });
}
```

### Integration Tests

Test complete user flows:

```dart
// test/integration/add_expense_flow_test.dart

void main() {
  testWidgets('should complete add expense flow', (tester) async {
    // Launch app
    await tester.pumpWidget(ExpenselyApp());
    
    // Navigate to add expense
    await tester.tap(find.byIcon(Icons.add));
    await tester.pumpAndSettle();
    
    // Fill form
    await tester.enterText(find.byKey(Key('amount')), '500');
    await tester.enterText(find.byKey(Key('merchant')), 'Restaurant');
    
    // Submit
    await tester.tap(find.byKey(Key('submit')));
    await tester.pumpAndSettle();
    
    // Verify success
    expect(find.text('Expense added'), findsOneWidget);
  });
}
```

## Performance Optimization

### Database Indexing

```dart
@collection
class ExpenseModel {
  @Id()
  String id;
  
  @Index()
  DateTime date;
  
  @Index()
  String categoryId;
  
  @Index()
  bool isFavorite;
}
```

### Lazy Loading

```dart
// Load transactions in pages
final transactionsProvider = AsyncNotifierProvider<TransactionsNotifier, List<Expense>>(
  () => TransactionsNotifier(),
);

class TransactionsNotifier extends AsyncNotifier<List<Expense>> {
  int _currentPage = 0;
  static const _pageSize = 20;

  @override
  Future<List<Expense>> build() => _loadPage(0);

  Future<List<Expense>> _loadPage(int page) async {
    final expenses = await ref.read(expenseRepositoryProvider).getExpenses(
      limit: _pageSize,
      offset: page * _pageSize,
    );
    return expenses.fold(
      (l) => throw l,
      (r) => r,
    );
  }

  Future<void> loadMore() async {
    _currentPage++;
    final newExpenses = await _loadPage(_currentPage);
    state = AsyncValue.data([...state.value!, ...newExpenses]);
  }
}
```

### Image Compression

```dart
Future<String?> compressImage(File imageFile) async {
  final compressed = await ImageCropping.cropImage(
    sourcePath: imageFile.path,
    aspectRatio: CropAspectRatio(ratioX: 1, ratioY: 1),
    maxWidth: 1024,
    maxHeight: 1024,
    quality: 80,
  );
  return compressed?.path;
}
```

## Security Considerations

### PIN Lock

```dart
class SecurityService {
  Future<void> setPin(String pin) async {
    final encrypted = await _encrypt(pin);
    await _prefs.setString('pin', encrypted);
  }

  Future<bool> verifyPin(String pin) async {
    final stored = await _prefs.getString('pin');
    if (stored == null) return false;
    final decrypted = await _decrypt(stored);
    return decrypted == pin;
  }
}
```

### Biometric Authentication

```dart
class SecurityService {
  Future<bool> authenticateWithBiometrics() async {
    final auth = LocalAuthentication();
    final canCheck = await auth.canCheckBiometrics;
    if (!canCheck) return false;

    try {
      return await auth.authenticate(
        localizedReason: 'Authenticate to access Expensely',
        options: AuthenticationOptions(
          stickyAuth: true,
          biometricOnly: true,
        ),
      );
    } catch (e) {
      return false;
    }
  }
}
```

## Migration Strategy

### Database Migrations

```dart
class DatabaseMigration implements IsarMigration {
  @override
  Future<void> run(IsarCollection collection) async {
    // Version 1 to 2: Add location fields
    await collection.updateSchema(
      addFields: [
        SchemaField('latitude', Type.double, nullable: true),
        SchemaField('longitude', Type.double, nullable: true),
      ],
    );
  }
}
```

### Data Migration

For breaking changes, provide migration scripts:

```dart
class DataMigrationService {
  Future<void> migrateToV2() async {
    final expenses = await _getAllExpenses();
    for (final expense in expenses) {
      // Transform old format to new format
      final updated = expense.copyWith(
        category: _migrateCategory(expense.oldCategory),
      );
      await _updateExpense(updated);
    }
  }
}
```

## Code Style Guidelines

### Naming Conventions

- **Files:** snake_case (e.g., `expense_form.dart`)
- **Classes:** PascalCase (e.g., `ExpenseForm`)
- **Variables/Functions:** camelCase (e.g., `totalAmount`)
- **Constants:** camelCase with `k` prefix (e.g., `kPrimaryColor`)
- **Enums:** PascalCase (e.g., `PaymentMethod`)
- **Providers:** camelCase with `Provider` suffix (e.g., `expenseProvider`)

### Documentation

Document all public APIs:

```dart
/// Manages expense CRUD operations.
/// 
/// This repository handles all data operations related to expenses,
/// including adding, updating, deleting, and retrieving expenses.
abstract class ExpenseRepository {
  /// Adds a new expense to the database.
  /// 
  /// Returns [Right] with the saved expense on success,
  /// or [Left] with a [Failure] on error.
  Future<Either<Failure, Expense>> addExpense(Expense expense);
}
```

### Linting Rules

See `analysis_options.yaml` for complete linting configuration.

Key rules:
- Always use `const` constructors where possible
- Prefer single quotes for strings
- Avoid `var` without type inference
- Use `final` for variables that don't change
- Always specify type annotations for public APIs
- Use trailing commas for better diffs

## Conclusion

This architecture ensures:

1. **Separation of Concerns:** Each layer has a single responsibility
2. **Testability:** Business logic is isolated and easy to test
3. **Maintainability:** Clear structure makes code easy to understand
4. **Scalability:** Feature-first organization supports growth
5. **Flexibility:** Easy to swap implementations (database, API, etc.)

Follow this architecture consistently across all features for a cohesive, maintainable codebase.
