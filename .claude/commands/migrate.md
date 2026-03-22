Perform the following database migration: $ARGUMENTS

## What to do

1. **Verify `exportSchema` and `schemaDirectory` first** — AutoMigration cannot work without schema
   JSON files. Check this before writing any migration code:

   ```kotlin
   // build.gradle.kts (KSP)
   room {
       schemaDirectory("$projectDir/schemas")
   }

   // build.gradle.kts (KAPT — different syntax)
   javaCompileOptions {
       annotationProcessorOptions {
           arguments["room.schemaLocation"] = "$projectDir/schemas"
       }
   }

   // @Database annotation
   @Database(exportSchema = true, version = N, ...)
   ```

   If `exportSchema = false` or `schemaDirectory` is missing, fix it and build once to generate
   the current schema JSON before proceeding. Commit the generated JSON — it is the source of
   truth for `MigrationTestHelper` and future AutoMigrations.

   Also check for `fallbackToDestructiveMigration()`. If it is present unconditionally, **stop
   and warn the user** — it silently drops all user data in production whenever a migration is
   missing. It is acceptable only in debug builds:
   ```kotlin
   if (BuildConfig.DEBUG) builder.fallbackToDestructiveMigration()
   ```

2. **Read the current schema** — confirm the before/after state:
   - Find the `@Database` class and note the current `version` (call it N)
   - For SQLDelight: note the current `schemaVersion` in `build.gradle.kts`
   - Note: if a migration is registered for versions N→N+1 but the `version` field is not
     incremented, Room throws `IllegalStateException` at runtime. Both must change together.

3. **Update the entity/model** — apply the schema change to the `@Entity` or `.sq` file before
   writing migration SQL, so the migration is derived from the actual diff:
   - For Room: update the `@Entity` field(s); add `@ColumnInfo(defaultValue = "...")` on any
     new non-null column so Room generates valid SQL in AutoMigration. Use type-correct defaults:
     - `TEXT` → `@ColumnInfo(defaultValue = "")`
     - `INTEGER` / `Boolean` → `@ColumnInfo(defaultValue = "0")`
     - `REAL` → `@ColumnInfo(defaultValue = "0.0")`
   - For SQLDelight: update the `.sq` table definition

4. **Determine migration type and apply it**:

   | Change | Strategy |
   |---|---|
   | Add nullable column | `AutoMigration(from, to)` — no spec |
   | Add non-null column with default | `AutoMigration(from, to)` — no spec (requires `@ColumnInfo(defaultValue = "...")`) |
   | Rename column | `AutoMigration` + `@RenameColumn` spec |
   | Rename table | `AutoMigration` + `@RenameTable` spec |
   | Drop column (minSdk ≥ 34) | `AutoMigration` + `@DeleteColumn` spec |
   | Drop column (minSdk < 34) | Manual `Migration` — recreate table |
   | Drop table | `AutoMigration` + `@DeleteTable` spec |
   | Data transform / complex change | Manual `Migration` — use expand-contract (see below) |
   | SQLDelight change | New `.sqm` file + bump `schemaVersion` |

   **Room AutoMigration** (increment version, add to list, wire spec when required):
   ```kotlin
   @Database(
       version = N + 1,
       autoMigrations = [
           ...,
           AutoMigration(from = N, to = N + 1),                    // no spec
           AutoMigration(from = N, to = N + 1, spec = MySpec::class) // with spec
       ]
   )
   class AppDatabase : RoomDatabase()

   // Spec with no DI — body is empty, annotations do the work
   @RenameColumn(tableName = "users", fromColumnName = "name", toColumnName = "full_name")
   class MySpec : AutoMigrationSpec

   // Spec with DI injection — annotate with @ProvidedAutoMigrationSpec and wire in builder
   @ProvidedAutoMigrationSpec
   @DeleteColumn(tableName = "users", columnName = "legacy_field")
   class MyProvidedSpec @Inject constructor(val dep: SomeDep) : AutoMigrationSpec
   ```

   When using `@ProvidedAutoMigrationSpec`, register it in the database builder:
   ```kotlin
   Room.databaseBuilder(context, AppDatabase::class.java, "app.db")
       .addAutoMigrationSpec(myProvidedSpec) // inject and pass the instance
       .build()
   ```

   **Room Manual Migration** (add to `databaseBuilder` in the same step):
   ```kotlin
   val MIGRATION_N_M = object : Migration(N, M) {
       override fun migrate(db: SupportSQLiteDatabase) {
           db.execSQL("ALTER TABLE users ADD COLUMN bio TEXT")
       }
   }

   // In DI / database builder:
   Room.databaseBuilder(context, AppDatabase::class.java, "app.db")
       .addMigrations(MIGRATION_N_M)
       .build()
   ```

   **Expand-contract for complex data transforms** — safe strategy for destructive changes that
   span multiple releases:
   - Release N→N+1: add the new column/table (expand), backfill data in the migration
   - Release N+1→N+2: drop the old column/table (contract) once all clients have migrated
   ```kotlin
   val MIGRATION_N_N1 = object : Migration(N, N + 1) {
       override fun migrate(db: SupportSQLiteDatabase) {
           db.execSQL("ALTER TABLE users ADD COLUMN full_name TEXT")
           db.execSQL("UPDATE users SET full_name = first_name || ' ' || last_name")
       }
   }
   // Drop first_name / last_name in the NEXT release after verifying backfill
   ```

   **Multi-step upgrade path** — Room applies migrations sequentially. If a user upgrades
   directly from v1 to v5, Room runs 1→2, 2→3, 3→4, 4→5 in order. Every intermediate migration
   must be registered; gaps will crash with `IllegalStateException` unless
   `fallbackToDestructiveMigration` is set (which loses data).

   **SQLDelight** — create the numbered migration file and bump the version:
   ```sql
   -- src/commonMain/sqldelight/migrations/N.sqm
   ALTER TABLE users ADD COLUMN bio TEXT;
   ```
   ```kotlin
   // build.gradle.kts
   sqldelight {
       databases {
           create("AppDatabase") {
               schemaVersion.set(N) // increment to match the new .sqm file number
           }
       }
   }
   ```
   Verify SQL syntax: `./gradlew generateSqlDelightInterface`
   Validate migration against baseline schema: `./gradlew verifySqlDelightMigration`

5. **Write tests**:

   **Room — MigrationTestHelper** (instrumented test, always required):
   ```kotlin
   @RunWith(AndroidJUnit4::class)
   class AppDatabaseMigrationTest {

       @get:Rule
       val helper = MigrationTestHelper(
           InstrumentationRegistry.getInstrumentation(),
           AppDatabase::class,
           listOf() // pass AutoMigrationSpec instances here if using @ProvidedAutoMigrationSpec
       )

       @Test
       fun migrate_N_to_M() {
           helper.createDatabase("test", N).use { db ->
               db.execSQL("INSERT INTO users (id, name) VALUES (1, 'Alice')")
           }
           helper.runMigrationsAndValidate("test", N + 1, true).use { db ->
               val cursor = db.query("SELECT bio FROM users WHERE id = 1")
               assertTrue(cursor.moveToFirst())
               assertNull(cursor.getString(0)) // verify new column default/null
           }
       }
   }
   ```
   `runMigrationsAndValidate` validates the schema against the exported JSON for the target
   version — it checks *all* prior schemas, not just the latest step.

   **SQLDelight — driver migration test** (common/shared test):
   ```kotlin
   class UsersDatabaseMigrationTest {
       @Test
       fun migrate_N_to_M() {
           val driver = JdbcSqliteDriver(JdbcSqliteDriver.IN_MEMORY)
           AppDatabase.Schema.create(driver) // creates at current schemaVersion
           // Insert seed data against old schema, then migrate
           AppDatabase.Schema.migrate(driver, oldVersion = N, newVersion = N + 1)
           // Query and assert new column/structure
       }
   }
   ```

---

## Output

Produce a checklist of every file touched:

```
- [ ] `XxxEntity.kt`         — describe field change
- [ ] `AppDatabase.kt`       — version N → N+1, migration registered
- [ ] `XxxMigrationTest.kt`  — test for N→N+1 added
- [ ] `schemas/.../N+1.json` — will be generated on next build (commit this)
```

Then report:
- **Migration type chosen and why**
- **SQL executed** in the migration
- **What the test verifies** (schema validity + data integrity)
- **Risks / caveats** — data loss potential, API level restrictions, irreversibility, whether
  expand-contract is needed across releases