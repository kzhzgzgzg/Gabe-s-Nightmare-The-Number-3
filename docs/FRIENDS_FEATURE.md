# Friends feature — requirements

**Status:** Requested; implementation pending original source files.

## Required local behavior
- Provide an **Add friend** action in the player profile or Friends panel.
- Accept a friend's nickname and trim leading/trailing whitespace.
- Reject an empty nickname.
- Prevent duplicates using case-insensitive comparison.
- Display the saved friends in a visible list.
- Allow removing a friend, preferably with confirmation or undo.
- Save the list locally and reload it when the game starts.
- Handle a missing or damaged save file without crashing; start with an empty list and preserve a backup where practical.

## Online presence and multiplayer
A local list can store nicknames while offline. Real-time **Online / In game** statuses, friend requests sent to other users, and joining a friend's session require an online service or game server. Until that exists, show a truthful **Offline / Local list** status rather than inventing presence.

## Suggested local data format

```json
{
  "friends": [
    {"nickname": "ExamplePlayer", "added_at": "2026-12-17T00:00:00Z"}
  ]
}
```

Store this file in the user's application data directory, not beside a protected installation executable.

## Acceptance checks
- Adding a new nickname makes it appear in the list.
- Adding the same nickname with different letter case is rejected.
- Empty input is rejected with a helpful message.
- Removing a nickname persists after restart.
- A missing or malformed save file does not prevent the game from starting.
