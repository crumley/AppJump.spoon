# AGENTS.md

Guidance for coding agents working in this repository. `CLAUDE.md` is a relative symlink to
this file, so both names read the same text.

AppJump is a Hammerspoon spoon: hotkeys that jump to (or summon) an app's window, bounce back,
and a window picker. `init.lua` is the whole spoon; the README's "Cross-Space focus" section
says how a jump settles focus. (The README's opening and Installation sections are still the
spoon template's.)

## Checks

There is no mise gate and no CI beyond the release workflow. Before handing back a change:

```sh
lua tests/focus_settle.lua               # deterministic fakes for timers, windows, spaces, input
luac -p init.lua tests/focus_settle.lua  # everything parses
```

The tests do not drive macOS. A jump across spaces, bounce-back, the picker, and Ghostty's
native tabs are checked by hand in a running Hammerspoon.

## How the spoon is shaped

- **It stands alone.** AppJump never calls another spoon. Where it shows another's knowledge,
  it takes a callback that the user's `init.lua` sets: the picker labels each window's space
  through `spaceLabel` (nil by default), which Ryan's dotfiles point at SpaceManager.
- **New behaviour is a setting**, off or unchanged by default, switched on by whoever loads the
  spoon.

## macOS facts this code relies on

- **Native tabs** (Ghostty, Safari, Finder, Terminal) expose only the selected tab of a tab
  group as a window. A tab switched away from still exists as an `hs.window` and still reads as
  visible, but focusing it from another space drags the whole group to the current space.
  AppJump therefore jumps only to windows the app exposes now; the reasoning is above
  `exposedWindows` in `init.lua`.
- **A hidden native tab reports no space** from `hs.spaces.windowSpaces`. `focusable()` relies
  on that to refuse such tabs; a minimized window is on no space either but is safe to restore.
- `app:allWindows()` and `hs.window.list` see only windows on the current space. Right after a
  reload, a window on another space is unknown until that space is visited.
- `hs.spaces.moveWindowToSpace` is unreliable on current macOS.

## Testing live

- Ask before a live test that changes apps the human is using, and clean up only what the test
  made.
- From the `hs` command line, never reload Hammerspoon through `hs -c` (it has crashed it; the
  pathwatcher reloads), and wrap calls in `timeout`, because `hs -c` hangs while Hammerspoon is
  busy or Mission Control is open.
