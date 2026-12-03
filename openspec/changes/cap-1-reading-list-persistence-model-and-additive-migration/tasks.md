## 1. Prisma model

- [x] 1.1 Add `model ReadingListEntry` (`userId Int`, `articleId Int`, `savedAt DateTime @default(now())`, composite `@@id([userId, articleId])`, `user`/`article` relations with `onDelete: Cascade`, `@@index([userId, savedAt(sort: Desc)])`) and the `readingListEntries ReadingListEntry[]` relation field to both `User` and `Article` in `backend/src/prisma/schema.prisma`; verify with `npx prisma validate`.
- [x] 1.2 Confirm the model adds no column or relation to any existing table beyond the two relation fields, and does not touch `_UserFavorites`; verify by reviewing `git diff src/prisma/schema.prisma`.

## 2. Additive migration and down script

- [x] 2.1 Create `backend/src/prisma/migrations/<timestamp>_reading_list_entry/migration.sql` with `CREATE TABLE "ReadingListEntry"`, the composite `PRIMARY KEY ("userId", "articleId")`, both `FOREIGN KEY ... ON DELETE CASCADE ... ON UPDATE CASCADE` clauses and `CREATE INDEX ... ("userId", "savedAt" DESC)`; verify the SQL contains both cascade clauses, the composite primary key and the descending index, and alters no existing table.
- [x] 2.2 Add the reviewed `down.sql` beside the migration containing `DROP TABLE "ReadingListEntry";`; verify it names only the new table.
- [x] 2.3 Run `npx prisma generate` and confirm the generated client exposes `readingListEntry` with `createMany`, `deleteMany`, `findMany` and `count`.

## 3. Verification against a real PostgreSQL

- [x] 3.1 Start a throwaway `postgres:15` container, run `npx prisma migrate deploy` against it and verify `\d "ReadingListEntry"` shows the composite primary key, both `ON DELETE CASCADE` foreign keys and the `(userId, savedAt DESC)` index.
- [x] 3.2 On that database, verify a duplicate `(userId, articleId)` insert is rejected with one row remaining, and that deleting the article and then the user each leave zero rows for the removed parent.
- [x] 3.3 Snapshot row counts for `Article`, `User`, `Comment`, `Tag` and `_UserFavorites`, run `down.sql`, run `migrate deploy` again, and verify the table is gone after the down step and the pre-existing tables are row-for-row unchanged after the forward step; then stop and remove the container.
- [x] 3.4 Run the backend unit suite (`npm test`) and confirm it reports no failure other than the seven known `auth.service.test.ts` failures accepted at the baseline; record the run.
