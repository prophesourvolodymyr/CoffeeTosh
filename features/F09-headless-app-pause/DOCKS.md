# F09 — Pause apps when the lid closes

A developer starts a Lid Closed session at their desk, keeps using Notion and Preview, then shuts the MacBook and leaves a coding agent running. Only then does CoffeeTosh pause the apps they chose. If the agent launches a browser to test its work, the browser runs normally. Opening the lid resumes the paused apps even if the headless session has hours left.

**Headless is a session mode, not evidence that the lid is closed.** CoffeeTosh may pause an app only while an active Lid Closed session and a confirmed closed physical lid coincide. An open or uncertain lid always takes precedence over the saved selection, timer, and suggestions.

## Choosing apps

**Menu bar.** Selecting Lid Closed reveals a “Pause apps when lid closes” row beneath the mode picker, before duration. It starts off. The switch enables the rule; “Choose Apps…” opens a compact picker in the popover without starting or stopping a session. The row shows the selected count, not a claim that those apps are paused. With Keep Awake selected, hide the row and preserve the choices. The picker remains available during a Lid Closed session.

**Settings → Lid Closed → Pause Apps.** This is the full editor for the same Mac user’s saved choices. The menu picker and Settings share one list and switch. Changes save immediately across both and survive relaunch. Turning the switch off retains the list. If saving fails, restore the last saved selection, explain the failure, and offer Retry. A request to resume must still take effect even if preferences cannot be saved.

Show the explanation “Only while the lid is closed. Apps stay open, but downloads, calls, and syncing may stop.” Separate selected apps, suggestions, and other running apps without duplicate rows. Each row has the app icon, name, a checkbox and, when relevant, a plain-language reason it is protected or skipped. Search filters names without clearing selections. Settings also lets the user add an installed Mac app that isn't running. A saved choice follows the actual application across launches, not another program with the same display name. Missing apps remain removable and marked “Unavailable.” Never launch an app to pause it.

While loading, keep saved rows visible and disable only unavailable choices. With no selection, show “No apps selected” and keep the session usable. With no matches, offer Clear Search. If the list cannot be read, offer Retry and leave uncertain apps running. The picker works offline. Back, Escape, or clicking outside dismisses the picker without undoing saved changes.

Use the existing grouped Settings rows, type sizes, amber selection accent and native focus ring. Keep the switch and summary visible while long lists scroll. Let explanations wrap. Use the existing Settings push and back transition; state changes update in place without rearranging the focused row. Reduce Motion replaces the slide with an immediate change. Tab moves between controls, Space toggles a focused choice, and VoiceOver reads the app name, selection, current state and reason. Never convey a pause or failure with color alone.

## What triggers a pause

| Situation | Behavior |
|---|---|
| No session, start awaiting authorization, failed start, or Keep Awake | Pause nothing, regardless of lid position. |
| Headless starts or continues with the lid open | Show “Waiting for lid to close” when enabled with a selection. All apps remain usable. Locking the screen, dimming it, starting a screen saver or disconnecting a display does not count as closing the lid. |
| Physical lid closes during an active headless session | Check the current session, lid, choices and protections again before pausing each eligible running app. Cancel pending pauses immediately if any condition changes. |
| Headless starts while already closed, including a remote start | Apply the same checks once startup succeeds. Do not require an open-close cycle. An uncertain launch history is not permission to pause. |
| Lid opens, even briefly | Cancel pending pauses and resume what CoffeeTosh paused. Do not wait for unlock, the menu bar, or the end of the timer. Preserve the existing lock policy and session. |
| Lid information is missing, stale or contradictory, or this Mac has no lid | Resume affected apps and suspend the rule. Explain “Lid state unavailable.” Never infer closure from display state. |
| Session ends, expires, changes mode or the switch turns off | Resume immediately, even with the lid closed. Ending the pause does not itself wake the display or change the power policy. |
| User removes a paused app or chooses Resume All | Resume the removed app or all paused apps now. Do not pause them again during this closed interval. Resume All does not stop headless mode or erase choices. |
| User adds apps or enables the rule while already closed | Save the change for the next closure or new session. Do not interrupt work already underway. |

Each closure is a fresh decision, not a replay of old process numbers. Rapid open-close changes must finish the previous resume before evaluating a new closure. A late pause result from an earlier closure must be undone. The same rules apply however the session started and whether the popover is visible or not.

## Automatic suggestions

CoffeeTosh identifies likely idle desktop apps locally. It considers recent user interaction, sustained background resource use and signs of ongoing work. For example, an untouched notes app that keeps using CPU can appear with “No recent interaction · background CPU use.” A large memory footprint alone is not evidence that an app is unnecessary.

Suggestions are **not authorization**. The user can select a suggestion in either picker or dismiss it in Settings. Dismissed apps stay out of suggestions until the user resets dismissals. A new suggestion never joins the pause list by itself. Recheck safety when the lid closes: an app that started a call, recording, transfer, sync, export or build since selection stays running when that work is detected. Show why. If activity cannot be assessed safely, skip the app. No suggestions is a normal state. Never inspect document contents, prompts, terminal text or browsing history, or send the app inventory off the Mac.

## Protecting agent work

**Protection overrides manual selection.** CoffeeTosh pauses only eligible instances of selected desktop apps already running at the start of the closed interval. It does not continually stop programs matching a name. Apps, binaries and helpers launched during that interval stay running, including a new instance of a selected app or a replacement for one that exited. An agent launch stays protected across later lid cycles while that work continues.

- Never pause agents, their launchers, terminals, shells, command-line tools, builds, runtimes, automation services, remote access, CoffeeTosh, macOS services or another user's processes. Settings lets the user mark additional agent hosts and dependencies “Always Keep Running.” This overrides a previous pause choice in both pickers and resumes an affected app immediately.
- Protect work started by an agent before closure too, including indirect launches through a shell, a broker or macOS opening an app on its behalf. A parent process name alone cannot prove an app is independent. If ownership or use is ambiguous, keep it running and show “May be needed by an agent.”
- An agent can request an existing app instead of launching another copy. Where this can be detected, resume the app before handing it work and keep it running for the rest of that closure. If reuse cannot be distinguished safely, exclude that app from pausing rather than risking a stalled agent. A browser used for automation is a common example.
- Treat an app and its exclusively owned helpers as one decision. Never pause a shared helper or an unrelated child merely because it sits under an app. If the group cannot be paused safely or only part succeeds, undo CoffeeTosh’s pauses for that app and report it as skipped. Other eligible apps are independent.

## Status, recovery and limits

Show actual results separately from preferences: for example, “2 paused · 1 skipped.” Opening the row shows each result and reason, plus Resume All whenever CoffeeTosh owns a pause. A permission denial leaves that app running; explain it without requesting broader privileges or interrupting the agent session. Never report an attempted pause as successful without confirmation.

A pause is temporary, not Force Quit. Windows normally remain in place and the app may appear unresponsive until resumed. Connections can time out. Pausing stops that process from doing CPU work; it does not guarantee free RAM, eliminate screen saver activity, or reserve resources for agents. CoffeeTosh never force-quits, relaunches or discards unsaved work to meet a resource target.

Recovery must work without an open menu or a healthy session controller. Remember exactly which running instances CoffeeTosh paused, and leave already-stopped processes alone. If the controller dies, independent recovery resumes those instances. If recovery cannot be guaranteed, do not start pausing. On restart reconcile outstanding pauses before accepting new ones. Never resume a replacement process, a reused process number or a different login's app. If an app exited, clear its entry without relaunching it. If resume fails, retain the outstanding entry, keep trying safely and show the app name with “Resume failed” and Retry until resolved. Do not show “All resumed” while any remain.

## Dependencies

The [session engine](../../3-FEATURES/F2%20-%20Coffeetosh%20System/F2-Doc.md) owns session lifetime, physical lid state and recovery. The [Mac interface](../../3-FEATURES/F3%20-%20Coffeetosh%20UI/F3-Doc.md) owns the mode picker, menu bar and Settings. F09 adds an optional rule to Lid Closed, not a third power mode. It does not require an iPhone, a particular agent vendor or a network connection.
