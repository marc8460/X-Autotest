# Fix Daily Goals Extension Activity Tracking

## What & Why
The Daily Goals counters stay at 0 because the Chrome extension doesn't reliably send activity events back to the Aura backend. When a user generates a post or reply via the extension on X.com or Threads, the action is never logged to the `daily_activity_events` table, so the Daily Goals page can't count it. The extension's `handlePost` function doesn't call `aura:log-activity` at all, and `handleReply` also skips it. The only place that calls it is the auto-post reply path in `content_x.js`, but even that fails silently if the Aura dashboard tab isn't open.

## Done looks like
- When the user generates and posts content via the extension on X.com, the "Posts created" counter on Daily Goals increments by 1 immediately
- When the user sends a reply via the extension on X.com, the "Replies posted" counter increments by 1 immediately
- When the user sends a reply via the extension on Threads, the "Replies posted" counter increments by 1 immediately
- When the user posts via the Aura dashboard's Unified Inbox (send-reply) or Composer (post-now), the counters also increment
- Activity logging works even if the Aura dashboard tab is not the active tab (as long as it's open somewhere)
- The "Log an action manually" section at the bottom of Daily Goals also works correctly

## Out of scope
- Tracking likes, quote tweets, or other actions from the extension (future work)
- Changing the goal targets or adding new goal types
- Any changes to the Trend Scanner (do not build or reference)

## Tasks
1. **Add `aura:log-activity` calls to extension post/reply flows** — In `background.js`, call `handleLogActivity('x', 'post_created')` after `handlePost` successfully inserts text, and `handleLogActivity('x', 'reply_posted')` after `handleReply` inserts text. In `content_x.js`, also log `post_created` when the user clicks the tweet button after text insertion (not just auto-post replies). In `content_threads.js`, ensure `reply_posted` is logged on both auto and manual reply paths.

2. **Make activity logging resilient** — Currently `handleLogActivity` in `background.js` silently fails if the Aura dashboard tab isn't found. Add a fallback that stores failed activity logs in `chrome.storage.local` and retries them next time the dashboard tab is detected (via `content_aura.js` connection).

3. **Verify server-side logging works end-to-end** — The `POST /api/extension/activity` endpoint must correctly insert into `daily_activity_events` and broadcast the SSE update. Add console logging to confirm events are received and stored. Make sure the `getActivityProgress` query returns correct counts.

4. **Verify dashboard reply/post endpoints also log correctly** — The Unified Inbox send-reply and Composer post-now endpoints must call `storage.logActivityEvent` after successful API calls for both X and Threads platforms. Ensure `broadcastUpdate({ type: "daily-goals-update" })` fires after each log.

## Relevant files
- `extension/background.js:169-177,211-260,320-348`
- `extension/content_x.js:1010-1028`
- `extension/content_threads.js:115-130`
- `extension/content_aura.js`
- `server/routes.ts:320-405,706-756,2795-2808,2810-2832`
- `server/storage.ts:474-500`
- `shared/schema.ts:236-247`
- `client/src/pages/DailyGoals.tsx`
