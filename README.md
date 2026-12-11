# Drag Window Across Virtual Desktops

A Windhawk mod prototype for moving a window to the neighboring Windows virtual desktop by scrolling while dragging its title bar.

> **Experimental:** this mod calls undocumented Windows virtual-desktop COM interfaces. It is enabled only on Windows builds 26100–26999, and has been exercised on build 26300.10248. An earlier test coincided with an Explorer crash in `WindowsInternal.ComposableShell.Experiences.Switcher.dll`; the precise cause was not established. Use the mod only if you are comfortable testing an experimental Explorer mod, and keep important work saved.

## What it does

The default gesture is:

1. Hold the left mouse button on a window's title bar.
2. Move the pointer enough for Windows to begin a window drag.
3. While keeping the button held, hold Ctrl and scroll the wheel.

The mod moves the dragged window to the adjacent virtual desktop, then asks Windows to switch desktops. Scrolling up selects the previous desktop; scrolling down selects the next. If a desktop switch ends Windows' native title-bar move loop, a pointer-follow fallback can continue positioning the window until the mouse button is released.

Normal scrolling or Ctrl+scrolling inside an application's content area should not start a drag. The mod requires a title-bar candidate and an active button drag before it handles wheel input.

## Install in Windhawk

1. Install and open Windhawk.
2. Choose **Create a New Mod**.
3. Paste the complete contents of [`drag-window-across-desktops.wh.cpp`](drag-window-across-desktops.wh.cpp) into the editor.
4. Compile the mod. Resolve any compiler errors before enabling it.
5. Enable the mod and open its settings.

The mod currently targets `explorer.exe`, as shown by its `@include` metadata. Its low-level mouse hook observes mouse activity system-wide while the mod is loaded in Explorer.

## Settings

| Setting | Default | Effect |
| --- | --- | --- |
| Trigger modifier | Ctrl | Modifier that must be held when the wheel is used. Options: Ctrl, Shift, Alt, or None. |
| Drag button | Left | Button used to begin the drag. Right and middle are custom drag modes and may suppress the matching title-bar click. |
| Wheel axis | Both | Accept vertical, horizontal, or either wheel. |
| Reverse direction | Off | Reverses the desktop direction. |
| Desktop switch cooldown | 750 ms | Minimum spacing between queued switch operations. The code clamps this setting to 750–2500 ms. |
| Debug logging | Off | Writes drag detection, wheel checks, queued actions, switch results, and fallback events to Windhawk's log. |

## Title-bar detection

For ordinary title bars, the code asks the window to hit-test the pointer and accepts `HTCAPTION`. Some applications draw their own title bars and report `HTCLIENT` instead. The prototype has a guarded fallback for a narrow top strip of windows that have `WS_CAPTION`: it will not mark that as an active drag until the window enters a native move loop or the window rectangle actually moves. This is intended to avoid treating tab strips and toolbars as window drags.

This custom-caption fallback was added after File Explorer tests reported `captionHit=0`. **It still needs runtime testing in Windhawk.** With Debug logging enabled, a useful click diagnostic is `customCaptionBand=1`; a successful start should then log `Title-bar drag started`.

## How the implementation works

- A low-level mouse hook watches button, movement, and wheel events.
- A drag candidate is accepted from a native caption hit, or from the guarded custom-caption strip.
- Wheel deltas are accumulated so partial wheel ticks do not cause a switch. The cooldown limits how quickly actions can be queued.
- A dedicated action thread initializes COM and communicates with Windows' virtual desktop manager. It finds the adjacent desktop, moves the dragged window's application view, and switches desktops.
- For the default Ctrl gesture, the switch is requested with the standard Win+Ctrl+Left/Right keyboard shortcut. Other modifier combinations use internal shell switching methods because Alt or Shift can interfere with that shortcut.
- If Windows ends the native move loop after switching, the hook thread can use `SetWindowPos` to keep the window under the pointer until release.

The virtual desktop manager interfaces and method indexes used by this mod are undocumented Windows internals. Microsoft may change them between Windows releases. The build check is a guard, not a guarantee of compatibility across every build in the allowed range.

## Testing and troubleshooting

Test one window and one wheel step at a time, with at least two virtual desktops available. First test a standard title bar, then test the specific application whose title bar behaves differently. Keep the Debug log open and verify both the visible desktop change and the window's location; a log line reporting that a switch operation returned success does not by itself prove what appeared on screen.

- **No `Drag-button down` entry:** confirm Debug logging is enabled and the Windhawk mod is loaded.
- **`captionHit=0, customCaptionBand=0`:** the clicked region was not recognized as a title bar candidate. The current fallback may not cover that app's custom title bar.
- **Custom caption candidate appears but no drag starts:** look for `Custom caption candidate not active yet; waiting for window move`. The window may be handling the click as a tab or toolbar action rather than moving the whole window.
- **`No adjacent desktop`:** there is no desktop in the requested direction, usually because the window is already at that end of the desktop list.
- **Explorer restarts or the taskbar disappears:** disable the mod if Windhawk remains usable, save the log, and report the exact Windows build and steps. Do not treat a successful HRESULT or a mod log line as proof that Explorer stayed stable.

In logs, `explorer.exe` is the process where Windhawk loaded this mod; it does not identify the application window being dragged. The logged `HWND` is a window handle, not an app name.

## Current validation status

- Observed on Windows build 26300.10248 with Windhawk 1.7.3 x64.
- User-reported tests showed the original build working for some windows, including a Codex window; individual applications may behave differently.
- File Explorer title-bar clicks produced `captionHit=0` in the previous version.
- The guarded custom-caption fallback and its new diagnostics have not yet been compiled and verified in Windhawk.
- The earlier Explorer crash has not been reproduced or tied to a specific code path.

Before sharing a release, compile and test the exact source version in Windhawk, update this validation section with the tested Windows and Windhawk versions, and keep the experimental status clear. Do not describe the mod as universally compatible.

## License

MIT, as declared in the Windhawk mod metadata.
