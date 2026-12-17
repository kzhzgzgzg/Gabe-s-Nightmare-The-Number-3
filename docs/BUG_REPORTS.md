# Bug reports and expected fixes

## BUG-001 — The digit 3 remains visible in Gabe Newell mode

**Status:** Open — original source code required.

### Expected behavior
- In Gabe Newell mode, every user-facing occurrence of the character `3` is displayed as `?`.
- This includes the timer/time label, counters, menu labels, notifications, and achievement text.
- Internal values remain unchanged. A stored score of 333 must still be 333; only its displayed text is masked in this mode.
- Switching back to Normal Player mode restores ordinary text rendering.

### Implementation guidance
Use one display-formatting function, such as `display_text(value, mode)`, at the UI rendering boundary. Do not mutate stored game state or use a timer-only counter replacement. All dynamic widgets should use the same formatter whenever they refresh.

### Likely cause (not confirmed)
The timer may be refreshed by a separate callback that writes directly to its label and bypasses the mode-specific formatter. The executable alone does not provide enough editable source to confirm this.

### QA checklist
1. Start in Normal Player mode and verify that the timer is readable.
2. Switch to Gabe Newell mode while the timer is running; every visible `3` should become `?` immediately.
3. Wait through several timer refreshes; the next refresh must not restore a visible `3`.
4. Switch back to Normal Player mode and confirm the normal time returns.
5. Close and reopen the game; verify that the saved time remains numerically correct.
