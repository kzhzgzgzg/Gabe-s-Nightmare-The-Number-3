# Friends feature

**Documented in the supplied Windows game package.**

The Windows game manual included with the supplied build describes the following profile and friends features:

- Players can edit their nickname, status, and profile picture.
- Friends can be added by nickname.
- Friend lists, friend codes, and avatars are saved locally.
- Profile and friends are preserved when campaign progress is reset.

These details are taken from the package's `README.txt`. They describe the documented game behavior; the editable Python source is not available here, so the implementation has not yet been independently reviewed or modified.

## Current limitations

A locally saved friends list does not by itself provide real-time online presence or multiplayer sessions. Do not display **Online / In game** statuses as real unless a server or online service is implemented and connected.

## Future improvements to consider

- Add duplicate-name validation if it is not already present.
- Add a clear remove-friend action.
- Improve feedback for invalid or empty nicknames.
- Add import/export or backup for the local friends list.
- Consider a server-backed friends system only if online status and joining friends are desired.

## QA checklist for the existing build

1. Add a friend by nickname.
2. Restart the game and confirm the friend remains in the list.
3. Check whether friend codes and avatars persist.
4. Reset campaign progress and confirm the profile and friends are preserved.
