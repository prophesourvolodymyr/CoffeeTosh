# CYCLES.md — CoffeeTosh

## F09 — Pause apps when the lid closes

[Feature specification](features/F09-headless-app-pause/DOCKS.md) · Depends on F02 session management and F03 Mac controls.

- [x] Document closed-lid app pausing and agent protection.
- [ ] Implement the shared menu-bar picker and Settings list, including Always Keep Running.
- [ ] Suggest idle apps locally and require user selection before pausing.
- [ ] Protect agent launches, reused apps, binaries, dependencies and uncertain ownership.
- [ ] Enforce physical lid and session conditions for every start path, including starts with the lid already closed.
- [ ] Resume on opening, stopping, expiry, manual override or loss of reliable lid state; recover after failures.
- [ ] Cover open-lid sessions, repeated closures, agent launches, partial pauses and crash recovery with focused checks.
- [ ] Human review of F09 behavior on Mac.
