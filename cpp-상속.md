# Realtime Chat & Presence Implementation Report

## Goal

Implement online visitor awareness and global realtime chat for a MapleStory-style mobile wedding invitation.

Visitors should be able to see other visitors in the same map, send chat messages from anywhere in the invitation game, view a persistent realtime chat log, and see MapleStory-style speech bubbles above characters when someone speaks.

## Core Changes

### 1. Supabase Client

- Added `src/services/supabaseClient.ts`.
- Uses `@supabase/supabase-js`.
- Reads:
  - `VITE_SUPABASE_URL`
  - `VITE_SUPABASE_PUBLISHABLE_KEY`
  - fallback: `VITE_SUPABASE_ANON_KEY`
- Client creation is lazy so the app can still run locally without env vars.

### 2. Persistent Global Chat

- Added `src/services/chatMessages.ts`.
- Uses Supabase table `wedding_chat_messages`.
- Implements:
  - fetch recent messages
  - insert outgoing messages
  - subscribe to realtime INSERT events
  - map DB rows into app message shape
  - sanitize nickname/body
  - dedupe messages by id
  - keep messages sorted chronologically
  - limit chat history to recent 80 messages

Important detail:

- Local sends and Supabase realtime echoes can produce the same message twice.
- `RealtimeChatLayer` tracks seen message IDs so the chat panel can dedupe and speech bubbles do not replay.

### 3. Supabase Schema

- Updated `supabase/schema.sql`.
- Added `wedding_chat_messages`:
  - `id uuid primary key`
  - `guest_id text`
  - `nickname text`
  - `character_id text`
  - `body text`
  - `created_at timestamptz`
- Enabled RLS.
- Allows anon select/insert for wedding chat.
- Adds table to `supabase_realtime` publication.
- Made chat policy/publication setup rerunnable:
  - `drop policy if exists` before recreating policies
  - publication add guarded by `pg_publication_tables`

Also updated:

- `.env.example`
- `README.md`
- `docs/setup.md`

### 4. Realtime Chat UI

Added/updated components:

- `src/components/RealtimeChatLayer.tsx`
  - owns chat fetch/subscribe/send state
  - emits `chat:message-received` after a new accepted message
  - prevents duplicate speech bubble events for already seen IDs

- `src/components/ChatWindow.tsx`
  - global realtime chat panel
  - opens from floating chat button
  - shows server-backed chat history
  - allows sending while panel is open
  - closes automatically on NPC/dialog/map-transition events

- `src/components/ChatInput.tsx`
  - one-line compose overlay for sending outside the chat panel
  - opens from keyboard shortcut or floating keyboard button
  - sanitizes and emits `chat:send`
  - closes on NPC open, chat panel toggle, or forced close

- `src/components/ChatButton.tsx`
  - floating button to toggle chat history

- `src/components/ChatKeyboardButton.tsx`
  - floating button to open direct chat input

- `src/components/ChatButton.module.css`
  - positions both floating chat buttons

### 5. Event Bus Changes

Updated `src/bridge/eventBus.ts`.

Main chat events:

- `chat:panel-toggle`
- `chat:panel-close`
- `chat:compose-open`
- `chat:force-close`
- `chat:send`
- `chat:send-failed`
- `chat:message-received`
- `chat:button-state`
- `presence:status`

Removed the older `chat:open` model and aligned comments with the new global persistent chat design.

### 6. Keyboard Controls

Updated `src/hooks/useKeyboardControls.ts`.

- When UI is not locked:
  - `Enter` opens chat compose
  - `/` opens chat compose
- When chat input/panel is open, UI lock prevents movement controls from interfering.
- Enter inside the chat input submits the message.

### 7. Realtime Presence

Added/updated:

- `src/services/presenceTypes.ts`
- `src/services/realtimePresence.ts`

Supabase Realtime setup:

- channel: `wedding-online-presence`
- presence key: `guestId`
- broadcast event: `position`

Behavior:

- Tracks visitor identity, map id, position, and facing.
- Presence track refreshes about every 1500ms.
- Position broadcast is throttled to about every 120ms.
- Incoming presence payloads are validated and clamped to scene bounds.
- Only visitors in the same map are rendered as remote characters.

### 8. Remote Guest Rendering

Added `src/game/sprites/RemoteGuestManager.ts`.

Responsibilities:

- Start/stop realtime presence for each scene.
- Create remote sprites for visitors in the same map.
- Add name tags above remote visitors.
- Smooth remote movement with interpolation.
- Listen for `chat:message-received`.
- Show MapleStory-style `ChatBubble`:
  - above a remote character if that visitor is in the current map
  - above the local character for the local visitor's own message

Review fix:

- `readPresenceIdentity()` now falls back to `local-guest` instead of an empty `guestId`.

### 9. Scene Integration

Updated:

- `src/game/scenes/HenesysScene.ts`
- `src/game/scenes/WeddingVillageScene.ts`

Changes:

- Preload guest character sprites.
- Create `RemoteGuestManager` after local player setup.
- Start realtime presence with current local position.
- Send local position during scene update.
- Enable/disable floating chat buttons through `chat:button-state`.
- Emit `chat:force-close` before:
  - NPC dialogs
  - map transitions
  - scene shutdown

### 10. App/GameContainer Integration

Updated:

- `src/App.tsx`
- `src/components/GameContainer.tsx`

Changes:

- Generate a session `guestId` on nickname submit using `crypto.randomUUID()`.
- Store `guestId`, nickname, and character id in Phaser registry.
- Mount `RealtimeChatLayer` during the game phase.
- Reset `guestId` on restart.

### 11. Test Support Fix

Updated `src/game/sprites/oneWayPlatform.ts`.

Reason:

- Existing tests mocked Phaser rectangles differently from runtime.
- Added compatibility helpers so test/runtime shape data stay aligned.

## Tests Added or Updated

### `tests/services/chatMessages.test.ts`

Covers:

- Supabase row mapping
- message dedupe/order/limit behavior
- presence payload validation and bounds clamping

### `tests/components/ChatWindow.test.tsx`

Covers:

- opening chat panel
- rendering server messages
- submitting sanitized chat through event bus
- auto-closing when NPC opens

### `tests/components/RealtimeChatLayer.test.tsx`

Covers:

- fetched historical messages are not replayed as speech bubbles
- locally sent message emits one speech-bubble event
- Supabase realtime echo of the same message does not emit a duplicate speech-bubble event

### Existing Tests Adjusted

Some scene/sprite tests were adjusted for the new presence/chat integration and stricter typing.

## Review Fixes After Initial Implementation

During review, these issues were found and fixed:

1. Duplicate speech bubbles
   - Cause: local send emitted a message, then Supabase realtime INSERT echo emitted the same message again.
   - Fix: track seen message IDs in `RealtimeChatLayer`.

2. Non-rerunnable SQL
   - Cause: repeated policy/publication creation could fail.
   - Fix: `drop policy if exists` and guarded publication add.

3. Empty presence key risk
   - Cause: missing registry `guestId` could become an empty string.
   - Fix: fallback to `local-guest`.

4. Stale comments/dead types
   - Cause: old volatile-chat design comments remained.
   - Fix: updated comments and removed unused legacy chat payload types.

## Validation Performed

Commands that passed:

```bash
npm run typecheck
npm run test:run
npm run build
```

Observed result:

- Typecheck passed.
- Full test suite passed: 57 test files, 397 tests.
- Production build passed.
- Local dev smoke check returned HTTP 200 for `http://127.0.0.1:5173/`.

Known non-fatal issue:

- Vite reports a large JS chunk warning after build. This is not caused by the chat/presence implementation and does not block functionality.

## Remaining Manual Verification

The app-side implementation is tested locally, but live Supabase behavior still needs manual verification after applying the SQL/env vars:

1. Open the invitation in two browsers or two devices.
2. Enter different nicknames/characters.
3. Confirm same-map visitors see each other.
4. Confirm messages appear in the global chat panel across maps.
5. Confirm speech bubbles appear above same-map speakers.
6. Confirm NPC dialogs and map transitions close chat UI/keyboard automatically.