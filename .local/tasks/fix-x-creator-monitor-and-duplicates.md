# Fix X Creator Monitor Alerts & Duplicate Creators

## What & Why
Two issues with the Creator Monitor:
1. X (Twitter) creator monitoring never sends alerts when tracked creators post new content. The root cause is that `fetchLatestXPost()` uses `getTwitterClient()` (system-level OAuth 1.0a client) which returns 403 errors from the Twitter API. It should use `getTwitterClientForUser(creator.userId)` instead, which uses the user's own OAuth 2.0 tokens that have proper access. Threads works fine because it uses HTML scraping.
2. Importing the X following list creates duplicate creator entries (76 shown when ~38 expected). The `watched_creators` table has no unique constraint on `(userId, username, platform)`, so `onConflictDoNothing()` only applies to the auto-generated `id` primary key and doesn't prevent duplicate username entries.

## Done looks like
- When a tracked X creator posts new content, the user receives a push notification and an in-app alert — matching the existing Threads behavior
- Importing the following list never creates duplicate creator entries
- Existing duplicates are cleaned up automatically
- The Creator Monitor shows the correct creator count (no doubles)

## Out of scope
- Changing Threads monitoring approach (HTML scraping works fine)
- Adding new monitoring features beyond fixing the existing ones

## Tasks
1. **Fix `fetchLatestXPost` in creator monitor** — Change from `getTwitterClient()` to `getTwitterClientForUser(creator.userId)`. Since `getCreatorsToCheck` returns creators from all users, group X creators by userId and fetch a client per user. Handle cases where no user client is available (fall back gracefully).

2. **Add unique constraint to `watched_creators` table** — Add a unique index on `(userId, username, platform)` in the Drizzle schema. Run `db:push` to apply.

3. **Clean up existing duplicates** — Write a one-time cleanup query that removes duplicate entries from `watched_creators`, keeping only the earliest entry per `(userId, username, platform)` combination.

4. **Harden `syncWatchedCreators` against race conditions** — Add a mutex/lock or dedup guard so concurrent `syncCreatorsToServer` calls from the extension don't create duplicates.

## Relevant files
- `server/creatorMonitor.ts`
- `server/twitter.ts:4-19,22-37`
- `server/storage.ts:523-551,559-563`
- `shared/schema.ts:249-262`
- `extension/background.js:112-147`
