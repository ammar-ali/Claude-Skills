---
name: data-storage
description: Choose and implement Android data storage: Room (SQLite), DataStore/SharedPreferences, files and scoped storage, MediaStore, encrypted storage, caching, migrations, backup and restore rules, and deleting user data. Use when asked where to store something, add or change a database schema, migrate data, handle files and media, or review storage and backup behaviour.
---

# Android data storage

## 1. Choosing
| Need | Use |
|---|---|
| A few settings/flags | **Jetpack DataStore** (Preferences) for new code; `SharedPreferences` is fine for small existing prefs (use `apply()`, never `commit()` on main; keep it small) |
| Structured, queryable, relational data, lists, history | **Room** (SQLite) with `Flow` queries |
| Typed single objects (settings with schema) | DataStore (Proto) or Preferences with a wrapper |
| Secrets/tokens | Android Keystore-backed encryption (`EncryptedSharedPreferences` is deprecated in favour of using Keystore/Tink directly; keep secrets minimal; prefer short-lived tokens) |
| Large files, caches, exports | App-specific files: `filesDir` (persistent, private), `cacheDir` (may be cleared), `getExternalFilesDir` (app-specific, no permission) |
| User's photos, videos, music, documents shared with other apps | **MediaStore**, or the Storage Access Framework / photo picker; avoid broad storage permissions |
| Remote/sync data | Repository with local database as the source of truth + sync (see android-architecture skill) |
Do not store large blobs in the database or preferences; store the file and keep its path/metadata.

## 2. Room essentials
- Entities are **storage models**; map to domain models in the repository; do not pass entities to the UI.
- DAOs expose `Flow<List<T>>` for observation and `suspend` functions for writes; run on Room's own dispatcher; no queries on the main thread.
- Indexes for columns you filter/sort/join on; avoid `SELECT *` for big rows; paging (`Paging 3`) for large lists; transactions (`@Transaction`) for multi-step writes.
- **Schema export:** `room.schemaLocation` set and the JSON files committed.
- **Migrations:** every schema change bumps the version and ships a `Migration` (or auto-migration with a spec); never rely on `fallbackToDestructiveMigration` for user data; **test migrations** with `MigrationTestHelper` for every released version -> current; keep old migrations.
- Keep type converters small and tested; store money as integer minor units or micros, time as UTC epoch millis/ISO, enums by stable codes (not ordinal).
- Database encryption only if the data warrants it (SQLCipher); remember it increases size and complexity.

## 3. Files, scoped storage and media
- Since Android 10/11 apps are limited to app-specific storage and MediaStore for shared media; broad file access requires special access and Play justification (see android-permissions skill).
- Read/write shared media through `ContentResolver`/`MediaStore` APIs and URIs; do not rely on raw paths of other apps' files; handle `IS_PENDING` when writing; request deletion/modification of other apps' media via `MediaStore.createDeleteRequest`/`createWriteRequest` (system confirmation).
- Use the **photo picker** and **`ActivityResultContracts.OpenDocument/CreateDocument`** for user-chosen files (no permission needed).
- Large operations (scans, compression, copies) run off the main thread, report progress, support cancellation, and write to a temp file then rename (atomic), so a crash never leaves half-written data.
- Check free space before big writes; handle `IOException` and full storage; clean temp/cache files you create.
- `FileProvider` for sharing app files with other apps; never expose raw `file://` URIs.

## 4. Preferences
Name keys as constants; one wrapper class per prefs file with typed properties; defaults in one place; do not put large JSON in prefs; migrate old keys when renaming (read old, write new, delete old once). Settings that must reach WorkManager/widgets/services should live in a store they can read safely (DataStore/prefs through the same wrapper, not through UI classes).

## 5. Backup, restore and device transfer
Decide what should and should not be backed up. Configure `android:allowBackup`, `dataExtractionRules` (Android 12+) and `fullBackupContent` (older): **exclude** tokens, device-specific IDs, caches, databases that cannot be restored consistently, secrets and anything that would be wrong on another device; include user content and settings that are safe. Test restore: install, use, back up (`adb shell bmgr`), uninstall, restore, check the app opens in a valid state. A restored database with a newer schema than the app or stale tokens must be handled.

## 6. Privacy and deletion
Store only what the feature needs; no personal data in logs, caches or analytics; give the user a way to delete their data (and delete server-side data if any); clear data on logout/account deletion; do not leave sensitive files in shared/external storage; mention stored data in the privacy policy (see privacy-policy skill); `android:hasFragileUserData` for apps handling sensitive data on uninstall prompts when relevant.

## 7. Task: add or change stored data
State what is stored, why, how big, how long, and who reads it. Choose the store (section 1); write the model + mapper + repository method; add a migration if a schema changes (and a migration test); add unit tests for mapping/edge cases; check backup rules and the privacy policy; test upgrade from the previous app version with real old data (install old build, create data, update, verify).

## 8. Task: review storage
Look for main-thread I/O, `commit()` on main, huge prefs, entities leaking to UI, missing indexes, destructive migrations, missing migration tests, files in the wrong location, raw external paths, missing temp-file cleanup, secrets stored in plain text, backup including sensitive data, data kept forever, no deletion path.
