# Aggregate Functions & Batch Fetching

Type-safe aggregates using StructuredQueries (NOT raw GRDB).

## Column Aggregate Functions

All column types support `.count()`. Numeric/Date types support additional aggregates:

```swift
// Count per group
$0.categoryId.count()         // count(categoryId)
$0.categoryId.count(distinct: true)  // count(DISTINCT categoryId)

// Numeric aggregates
$0.price.sum()              // sum(price)
$0.price.avg()              // avg(price)

// Min/Max (works on Date, String, Numeric)
$0.createdAt.max()          // max(createdAt)
$0.createdAt.min()          // min(createdAt)
```

## GROUP BY with Aggregates

Use `.group()` then `.select()` with aggregate functions:

```swift
// Count items per category
let counts: [(UUID, Int)] = try Item
    .group { $0.categoryId }
    .select { ($0.categoryId, $0.categoryId.count()) }
    .fetchAll(db)

// Multiple aggregates
let stats: [(UUID, Int, Date?)] = try Item
    .group { $0.categoryId }
    .select { ($0.categoryId, $0.categoryId.count(), $0.createdAt.max()) }
    .fetchAll(db)

// With HAVING clause
let activeCategories = try Item
    .group { $0.categoryId }
    .having { $0.categoryId.count() > 5 }
    .select { $0.categoryId }
    .fetchAll(db)
```

## Batch Fetch Pattern (Avoid N+1)

**Problem:** `@Fetch` in each row view = N+1 queries

```swift
// N+1 ANTI-PATTERN - One query per row
struct RowView: View {
    @Fetch(ItemCountRequest(categoryId: id)) var count: Int  // BAD
}
```

**Solution:** Single batch query in parent feature state

```swift
// CORRECT - Single query for all counts
struct AllItemCountsRequest: FetchKeyRequest {
    typealias Value = [Category.ID: Int]

    func fetch(_ db: Database) throws -> [Category.ID: Int] {
        let rows: [(UUID, Int)] = try Item
            .group { $0.categoryId }
            .select { ($0.categoryId, $0.categoryId.count()) }
            .fetchAll(db)
        return Dictionary(uniqueKeysWithValues: rows)
    }
}

// In parent feature state (TCA)
@Fetch(AllItemCountsRequest()) var itemCounts: [Category.ID: Int] = [:]

// Access in view
store.itemCounts[category.id] ?? 0
```

## DO NOT Use Raw GRDB

SQLiteData uses StructuredQueries. Avoid GRDB's query interface:

```swift
// WRONG - GRDB patterns don't work with SQLiteData
let rows = try Item
    .select(Column("categoryId"), count(Column("categoryId")))  // NO
    .group(Column("categoryId"))
    .fetchAll(db)

// WRONG - Raw SQL with Row
let rows = try Row.fetchAll(db, sql: "SELECT categoryId, COUNT(*)")  // NO

// CORRECT - StructuredQueries
let rows = try Item
    .group { $0.categoryId }
    .select { ($0.categoryId, $0.categoryId.count()) }
    .fetchAll(db)
```

## Common Patterns

### Dictionary from Grouped Query

```swift
// Tuple array to dictionary
let rows: [(UUID, Int)] = try Item
    .group { $0.foreignKey }
    .select { ($0.foreignKey, $0.foreignKey.count()) }
    .fetchAll(db)

return Dictionary(uniqueKeysWithValues: rows)
```

### Conditional Aggregates

```swift
// Count with filter
$0.status.count(filter: $0.isActive)

// JSON array aggregate with filter
$0.title.jsonGroupArray(filter: $0.isActive)
```
