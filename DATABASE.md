# Expensely Database Documentation

## Overview

Expensely uses **Isar** database for local storage. Isar is a fast, lightweight, NoSQL embedded database optimized for Flutter applications.

## Database Schema

### Collections

#### 1. Expense Collection

Stores all expense records.

```dart
@collection
class ExpenseModel {
  @Id()
  String id; // UUID
  
  @Index()
  double amount;
  
  String? merchant;
  
  @Index()
  String? categoryId;
  
  String paymentMethod; // cash, card, upi, other
  
  String? notes;
  
  String? receiptImagePath;
  
  double? locationLatitude;
  
  double? locationLongitude;
  
  @Index()
  @DateTime()
  int expenseDate; // Unix timestamp (start of day)
  
  @DateTime()
  int expenseTime; // Unix timestamp (specific time)
  
  @Index()
  bool isFavorite;
  
  @DateTime()
  int createdAt;
  
  @DateTime()
  int updatedAt;
  
  // Relationships
  @Backlink(to: 'categoryId')
  final category = IsarLinks<CategoryModel>();
}
```

**Indexes:**
- `amount` - For filtering by amount range
- `categoryId` - For category-based queries
- `expenseDate` - For date range queries (most common)
- `isFavorite` - For quick favorite filtering

**Constraints:**
- `amount` must be > 0
- `expenseDate` cannot be null
- `id` is auto-generated UUID

---

#### 2. Category Collection

Stores expense categories (both default and custom).

```dart
@collection
class CategoryModel {
  @Id()
  String id; // UUID or predefined ID for defaults
  
  @Index()
  String name;
  
  String iconData; // Icon code point
  
  String colorHex; // Hex color code
  
  bool isCustom;
  
  bool isDefault;
  
  @DateTime()
  int createdAt;
  
  // Relationships
  @Backlink(to: 'categoryId')
  final expenses = IsarLinks<ExpenseModel>();
}
```

**Default Categories:**

| ID | Name | Icon | Color |
|----|------|------|-------|
| `cat_food` | Food | restaurant | #FF6B6B |
| `cat_transport` | Transport | directions_car | #4ECDC4 |
| `cat_shopping` | Shopping | shopping_bag | #45B7D1 |
| `cat_bills` | Bills & Utilities | receipt_long | #FFA07A |
| `cat_entertainment` | Entertainment | movie | #98D8C8 |
| `cat_health` | Health & Medical | local_hospital | #F7DC6F |
| `cat_education` | Education | school | #BB8FCE |
| `cat_travel` | Travel | flight | #85C1E9 |
| `cat_personal` | Personal Care | face | #F8B500 |
| `cat_home` | Home & Garden | home | #77DD77 |
| `cat_insurance` | Insurance | security | #AEC6CF |
| `cat_gifts` | Gifts & Donations | card_giftcard | #FFB3BA |
| `cat_other` | Other | more_horiz | #B39EB5 |

---

#### 3. Settings Collection

Stores application settings as key-value pairs.

```dart
@collection
class SettingModel {
  @Id()
  String key;
  
  String value;
  
  @DateTime()
  int updatedAt;
}
```

**Settings Keys:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `theme_mode` | String | `system` | light, dark, system |
| `currency_code` | String | `INR` | ISO currency code |
| `currency_symbol` | String | `₹` | Currency symbol |
| `language_code` | String | `en` | Language code |
| `onboarding_complete` | bool | `false` | Onboarding status |
| `pin_enabled` | bool | `false` | PIN lock enabled |
| `biometric_enabled` | bool | `false` | Biometric lock enabled |
| `notifications_enabled` | bool | `true` | Notifications on/off |
| `daily_reminder_time` | String | `20:00` | Daily summary time |
| `weekly_reminder_day` | String | `monday` | Weekly report day |
| `backup_frequency` | String | `manual` | manual, daily, weekly |
| `last_backup_date` | int | `null` | Last backup timestamp |
| `data_usage_warning` | bool | `true` | Show data size warning |

---

#### 4. Report Cache Collection (Optional Optimization)

Caches generated reports for quick access.

```dart
@collection
class ReportCacheModel {
  @Id()
  String id;
  
  String reportType; // daily, weekly, monthly, yearly, custom
  
  @Index()
  @DateTime()
  int startDate;
  
  @Index()
  @DateTime()
  int endDate;
  
  String dataJson; // Serialized report data
  
  @DateTime()
  int generatedAt;
  
  @DateTime()
  int expiresAt;
}
```

---

## Database Initialization

```dart
// services/database/database_service.dart

import 'package:isar/isar.dart';
import 'package:path_provider/path_provider.dart';

class DatabaseService {
  static late Isar _db;
  
  Future<void> initialize() async {
    final dir = await getApplicationDocumentsDirectory();
    
    _db = await Isar.open([
      ExpenseModelSchema,
      CategoryModelSchema,
      SettingModelSchema,
      ReportCacheModelSchema,
    ], directory: dir.path);
    
    // Initialize default categories if first run
    await _initializeDefaultCategories();
  }
  
  Isar get db => _db;
  
  Future<void> _initializeDefaultCategories() async {
    final count = await _db.categories.count();
    if (count == 0) {
      await _db.writeTxn(() async {
        final defaultCategories = [
          CategoryModel()
            ..id = 'cat_food'
            ..name = 'Food'
            ..iconData = 'restaurant'
            ..colorHex = '#FF6B6B'
            ..isCustom = false
            ..isDefault = true
            ..createdAt = DateTime.now().millisecondsSinceEpoch,
          // ... add all default categories
        ];
        await _db.categories.putAll(defaultCategories);
      });
    }
  }
  
  Future<void> close() async {
    await _db.close();
  }
}
```

---

## Common Queries

### Expense Queries

#### Get All Expenses (Paginated)

```dart
Future<List<ExpenseModel>> getExpenses({
  int limit = 20,
  int offset = 0,
}) async {
  return await _db.expenses
    .filter()
    .sortByExpenseDateDesc()
    .offset(offset)
    .limit(limit)
    .findAll();
}
```

#### Get Expenses by Date Range

```dart
Future<List<ExpenseModel>> getExpensesByDateRange({
  required DateTime startDate,
  required DateTime endDate,
}) async {
  return await _db.expenses
    .filter()
    .expenseDateBetween(
      startDate.millisecondsSinceEpoch,
      endDate.millisecondsSinceEpoch,
    )
    .sortByExpenseDateDesc()
    .findAll();
}
```

#### Get Today's Expenses

```dart
Future<List<ExpenseModel>> getTodayExpenses() async {
  final now = DateTime.now();
  final startOfDay = DateTime(now.year, now.month, now.day);
  final endOfDay = startOfDay.add(const Duration(days: 1));
  
  return await _db.expenses
    .filter()
    .expenseDateGreaterOrEqual(startOfDay.millisecondsSinceEpoch)
    .and()
    .expenseDateLessThan(endOfDay.millisecondsSinceEpoch)
    .findAll();
}
```

#### Get Total Spending by Period

```dart
Future<double> getTotalSpending({
  required DateTime startDate,
  required DateTime endDate,
}) async {
  final expenses = await _db.expenses
    .filter()
    .expenseDateBetween(
      startDate.millisecondsSinceEpoch,
      endDate.millisecondsSinceEpoch,
    )
    .findAll();
  
  return expenses.fold(0.0, (sum, e) => sum + e.amount);
}
```

#### Get Favorite Expenses

```dart
Future<List<ExpenseModel>> getFavoriteExpenses() async {
  return await _db.expenses
    .filter()
    .isFavoriteEqualTo(true)
    .sortByExpenseDateDesc()
    .findAll();
}
```

#### Search Expenses

```dart
Future<List<ExpenseModel>> searchExpenses(String query) async {
  return await _db.expenses
    .filter()
    .merchantContains(query, caseSensitive: false)
    .or()
    .notesContains(query, caseSensitive: false)
    .sortByExpenseDateDesc()
    .findAll();
}
```

---

### Category Queries

#### Get All Categories

```dart
Future<List<CategoryModel>> getAllCategories() async {
  return await _db.categories
    .filter()
    .sortByIsDefaultDesc()
    .thenByName()
    .findAll();
}
```

#### Get Category with Expense Count

```dart
Future<Map<String, dynamic>> getCategoryWithCount(String categoryId) async {
  final category = await _db.categories.get(categoryId);
  if (category == null) throw Exception('Category not found');
  
  await category.expenses.load();
  final count = category.expenses.length;
  
  return {
    'category': category,
    'expenseCount': count,
  };
}
```

#### Get Top Categories by Spending

```dart
Future<List<Map<String, dynamic>>> getTopCategories({
  required DateTime startDate,
  required DateTime endDate,
  int limit = 5,
}) async {
  final expenses = await _db.expenses
    .filter()
    .expenseDateBetween(
      startDate.millisecondsSinceEpoch,
      endDate.millisecondsSinceEpoch,
    )
    .findAll();
  
  // Group by category
  final Map<String, double> categoryTotals = {};
  for (final expense in expenses) {
    final categoryId = expense.categoryId ?? 'cat_other';
    categoryTotals[categoryId] = 
      (categoryTotals[categoryId] ?? 0) + expense.amount;
  }
  
  // Sort and limit
  final sorted = categoryTotals.entries
    .toList()
    ..sort((a, b) => b.value.compareTo(a.value));
  
  final result = <Map<String, dynamic>>[];
  for (final entry in sorted.take(limit)) {
    final category = await _db.categories.get(entry.key);
    result.add({
      'category': category,
      'total': entry.value,
      'percentage': 0, // Calculate based on total spending
    });
  }
  
  return result;
}
```

---

### Settings Queries

#### Get Setting

```dart
Future<String?> getSetting(String key) async {
  final setting = await _db.settings.get(key);
  return setting?.value;
}
```

#### Update Setting

```dart
Future<void> updateSetting(String key, String value) async {
  await _db.writeTxn(() async {
    final setting = SettingModel()
      ..key = key
      ..value = value
      ..updatedAt = DateTime.now().millisecondsSinceEpoch;
    
    await _db.settings.put(setting);
  });
}
```

---

## CRUD Operations

### Create Expense

```dart
Future<ExpenseModel> createExpense(ExpenseModel expense) async {
  return await _db.writeTxn(() async {
    expense.createdAt = DateTime.now().millisecondsSinceEpoch;
    expense.updatedAt = expense.createdAt;
    await _db.expenses.put(expense);
    return expense;
  });
}
```

### Update Expense

```dart
Future<ExpenseModel> updateExpense(ExpenseModel expense) async {
  return await _db.writeTxn(() async {
    expense.updatedAt = DateTime.now().millisecondsSinceEpoch;
    await _db.expenses.put(expense);
    return expense;
  });
}
```

### Delete Expense

```dart
Future<void> deleteExpense(String id) async {
  await _db.writeTxn(() async {
    await _db.expenses.delete(id);
  });
}
```

### Bulk Delete (for "Delete All Data")

```dart
Future<void> deleteAllExpenses() async {
  await _db.writeTxn(() async {
    await _db.expenses.clear();
  });
}
```

---

## Migrations

### Schema Versioning

```dart
class DatabaseMigration {
  static const int currentVersion = 1;
  
  static Future<void> migrate(Isar db, int oldVersion, int newVersion) async {
    if (oldVersion < 2 && newVersion >= 2) {
      // Migration from v1 to v2: Add location fields
      await db.writeTxn(() async {
        final collection = db.expenses;
        // Isar handles schema evolution automatically for new fields
      });
    }
    
    if (oldVersion < 3 && newVersion >= 3) {
      // Migration from v2 to v3: Add new category
      await db.writeTxn(() async {
        final newCategory = CategoryModel()
          ..id = 'cat_investment'
          ..name = 'Investment'
          ..iconData = 'trending_up'
          ..colorHex = '#50C878'
          ..isCustom = false
          ..isDefault = true
          ..createdAt = DateTime.now().millisecondsSinceEpoch;
        
        await db.categories.put(newCategory);
      });
    }
  }
}
```

### Data Migration

For breaking changes requiring data transformation:

```dart
class DataMigration {
  static Future<void> migrateCategoriesV1ToV2(Isar db) async {
    final categories = await db.categories.filter().isDefaultEqualTo(false).findAll();
    
    await db.writeTxn(() async {
      for (final category in categories) {
        // Transform old format to new format
        category.iconData = _migrateIcon(category.iconData);
        await db.categories.put(category);
      }
    });
  }
  
  static String _migrateIcon(String oldIcon) {
    // Mapping logic
    return oldIcon;
  }
}
```

---

## Backup & Restore

### Export Data

```dart
Future<String> exportData() async {
  final expenses = await _db.expenses.findAll();
  final categories = await _db.categories.findAll();
  final settings = await _db.settings.findAll();
  
  final data = {
    'version': 1,
    'exportedAt': DateTime.now().toIso8601String(),
    'expenses': expenses.map((e) => e.toJson()).toList(),
    'categories': categories.map((c) => c.toJson()).toList(),
    'settings': settings.map((s) => s.toJson()).toList(),
  };
  
  return jsonEncode(data);
}
```

### Import Data

```dart
Future<void> importData(String jsonData) async {
  final data = jsonDecode(jsonData) as Map<String, dynamic>;
  
  await _db.writeTxn(() async {
    // Clear existing data
    await _db.expenses.clear();
    await _db.categories.clear();
    await _db.settings.clear();
    
    // Import categories first (foreign key dependency)
    final categories = (data['categories'] as List)
      .map((c) => CategoryModel.fromJson(c))
      .toList();
    await _db.categories.putAll(categories);
    
    // Import expenses
    final expenses = (data['expenses'] as List)
      .map((e) => ExpenseModel.fromJson(e))
      .toList();
    await _db.expenses.putAll(expenses);
    
    // Import settings
    final settings = (data['settings'] as List)
      .map((s) => SettingModel.fromJson(s))
      .toList();
    await _db.settings.putAll(settings);
  });
}
```

---

## Performance Optimization

### Indexes Summary

| Collection | Field | Purpose |
|-----------|-------|---------|
| Expense | `expenseDate` | Date range queries (most frequent) |
| Expense | `categoryId` | Category filtering |
| Expense | `isFavorite` | Favorite filtering |
| Expense | `amount` | Amount range queries |
| Category | `name` | Category search/sort |
| Category | `isDefault` | Default vs custom sorting |
| ReportCache | `startDate`, `endDate` | Cache lookup |

### Query Optimization Tips

1. **Use Filters Early:** Apply filters before sorting
2. **Limit Results:** Always use `.limit()` for lists
3. **Avoid Loading Links Unnecessarily:** Only load `IsarLinks` when needed
4. **Use Transactions:** Batch writes in transactions
5. **Cache Frequently Used Queries:** Use `ReportCacheModel` for complex aggregations

### Example Optimized Query

```dart
// ❌ Slow: Loads all expenses then filters in memory
final all = await _db.expenses.findAll();
final filtered = all.where((e) => e.amount > 100).toList();

// ✅ Fast: Filter at database level
final filtered = await _db.expenses
  .filter()
  .amountGreaterThan(100)
  .limit(20)
  .findAll();
```

---

## Data Integrity

### Constraints Enforcement

```dart
class ExpenseValidator {
  static Either<Failure, ExpenseModel> validate(ExpenseModel expense) {
    if (expense.amount <= 0) {
      return Left(ValidationFailure('Amount must be greater than 0'));
    }
    
    if (expense.expenseDate > DateTime.now().millisecondsSinceEpoch) {
      return Left(ValidationFailure('Expense date cannot be in the future'));
    }
    
    if (expense.merchant != null && expense.merchant!.length > 100) {
      return Left(ValidationFailure('Merchant name too long'));
    }
    
    return Right(expense);
  }
}
```

### Transaction Safety

Always wrap multiple writes in transactions:

```dart
await _db.writeTxn(() async {
  // Multiple operations
  await _db.expenses.put(expense);
  await _db.settings.put(setting);
  // All succeed or all fail
});
```

---

## Testing

### Test Database Setup

```dart
// test/helpers/test_database.dart

import 'package:isar/isar.dart';
import 'dart:io';

class TestDatabase {
  static late Isar db;
  
  static Future<void> setup() async {
    final tempDir = await Directory.systemTemp.createTemp();
    
    db = await Isar.open([
      ExpenseModelSchema,
      CategoryModelSchema,
      SettingModelSchema,
    ], directory: tempDir.path);
  }
  
  static Future<void> teardown() async {
    await db.close();
  }
  
  static Future<void> clear() async {
    await db.writeTxn(() async {
      await db.expenses.clear();
      await db.categories.clear();
      await db.settings.clear();
    });
  }
}
```

### Test Example

```dart
void main() {
  setUpAll(() async {
    await TestDatabase.setup();
  });
  
  tearDownAll(() async {
    await TestDatabase.teardown();
  });
  
  tearDown(() async {
    await TestDatabase.clear();
  });
  
  test('should create expense', () async {
    final expense = ExpenseModel()
      ..id = 'test-id'
      ..amount = 500
      ..expenseDate = DateTime.now().millisecondsSinceEpoch;
    
    await TestDatabase.db.writeTxn(() async {
      await TestDatabase.db.expenses.put(expense);
    });
    
    final saved = await TestDatabase.db.expenses.get('test-id');
    expect(saved, isNotNull);
    expect(saved!.amount, equals(500));
  });
}
```

---

## Troubleshooting

### Common Issues

1. **Database Locked**
   - Ensure only one Isar instance is open
   - Close database on app termination
   
2. **Migration Failures**
   - Test migrations thoroughly before release
   - Provide rollback mechanism
   
3. **Performance Issues**
   - Check for missing indexes
   - Review query patterns
   - Implement pagination

### Debugging Queries

```dart
// Enable Isar logging
Isar.logLevel = LogLevel.verbose;

// Profile query performance
final stopwatch = Stopwatch()..start();
final results = await _db.expenses.filter().findAll();
stopwatch.stop();
print('Query took ${stopwatch.elapsedMilliseconds}ms');
```

---

## Conclusion

This database design ensures:

- **Fast Queries:** Proper indexing for common operations
- **Data Integrity:** Constraints and validation
- **Scalability:** Efficient handling of 10,000+ expenses
- **Flexibility:** Easy to add new fields/collections
- **Backup Support:** Simple export/import mechanisms

Follow these patterns consistently for optimal database performance.
