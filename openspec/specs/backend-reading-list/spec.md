# backend-reading-list Specification

## Purpose
Persists each reader's private "read later" saves in PostgreSQL so a reading list can be ordered by save time, holds at most one entry per reader and article, and disappears with the article or the reader — all enforced by the database rather than by application code.

## Requirements

### Requirement: Persist a save with reader, article and saved time

The backend SHALL store each save as a `ReadingListEntry` with `userId`, `articleId` and `savedAt` (default `now()`).

#### Scenario: Migration creates the table

- **WHEN** `npx prisma migrate deploy` runs on a clean PostgreSQL database
- **THEN** the `ReadingListEntry` table exists with columns `userId`, `articleId` and `savedAt`, and `savedAt` defaults to the current timestamp

#### Scenario: Saved time is stored

- **WHEN** a save is inserted
- **THEN** the row has a non-null `savedAt` value that can be ordered

### Requirement: One save per reader and article, enforced by the database

The table SHALL have a composite primary key `(userId, articleId)`.

#### Scenario: Duplicate insert is rejected

- **WHEN** a second row with the same `userId` and `articleId` is inserted directly
- **THEN** PostgreSQL raises a unique/primary-key violation and the row count for that pair stays 1

### Requirement: Deleting an article removes its saves

Both foreign keys SHALL use `ON DELETE CASCADE`.

#### Scenario: Article delete cascades

- **WHEN** an article with saved entries is deleted
- **THEN** all `ReadingListEntry` rows for that article are removed and no orphan remains

### Requirement: Deleting a user removes their saves

The `user` foreign key SHALL use `ON DELETE CASCADE`, so a user removed directly in the database leaves no reading-list rows behind.

#### Scenario: User delete cascades

- **WHEN** a user with saved entries is deleted directly in the database
- **THEN** all `ReadingListEntry` rows for that user are removed

### Requirement: List ordering is index-backed

The table SHALL have an index on `(userId, savedAt DESC)`.

#### Scenario: Index supports newest-first lookup

- **WHEN** the list query filters by `userId` and orders by `savedAt` descending
- **THEN** the query plan can use the `(userId, savedAt DESC)` index

### Requirement: The down script reverses only the additive change

A reviewed `down.sql` SHALL sit beside the migration and drop only the new table.

#### Scenario: Down script leaves existing data intact

- **WHEN** `down.sql` runs after the migration
- **THEN** the `ReadingListEntry` table and its indexes are gone, and `Article`, `User`, `Comment`, `Tag` and `_UserFavorites` keep their rows unchanged

### Requirement: The migration is repeatable forward, down, forward

The migration and its `down.sql` SHALL each be re-runnable in the sequence forward, down, forward without damaging existing data.

#### Scenario: Forward, down, forward on a populated database

- **WHEN** the migration runs, `down.sql` runs, then the migration runs again on a database that already holds articles, users and favourites
- **THEN** each step succeeds and the pre-existing tables are row-for-row unchanged
