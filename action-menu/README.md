# action-menu

A small popup action selector for Linux Mint (Cinnamon, X11), opened with the
Copilot key. It is a semi-transparent black box in the middle of the screen;
press one key to pick an action:

| Key | Action                                                                  |
| --- | ----------------------------------------------------------------------- |
| `,` | Switch to workspace 2 and raise the dev kitty window, or open one       |
| `.` | Bring Bitwarden to the current workspace and raise it                   |
| `-` | Bring Obsidian to the current workspace and raise it                    |

You don't have to wait for it: press the Copilot key and the action key
straight after each other, as fast as you like. The key is caught even before
the menu is drawn.

Any other key or a click closes it. To add or change actions,
edit `ACTIONS` near the top of `action-menu`.

The dev window is a kitty started with `--class dev-term`, running the `dev`
function from `~/.bashrc`. Bitwarden and Obsidian are Flatpaks; if one isn't
running, the menu starts it.

## Requirements

- `python3-gi` (GTK 3; preinstalled on Mint)
- `wmctrl`
- kitty at `~/.local/bin/kitty`

## Setup

The menu runs in the background from login and catches the Copilot key itself;
it is not a Cinnamon shortcut. Link the script into `~/bin` and the autostart
entry into `~/.config/autostart`, then start it once by hand:

```sh
mkdir -p ~/bin ~/.config/autostart
ln -s ~/conf-linux/action-menu/action-menu ~/bin/action-menu
ln -s ~/conf-linux/action-menu/action-menu.desktop ~/.config/autostart/
setsid -f ~/bin/action-menu
```

After changing the script, restart it:

```sh
pkill -f '^python3 .*/bin/action-menu'; setsid -f ~/bin/action-menu
```

If it exits with "the Copilot key is taken", either it is already running or
the key is still bound in System Settings -> Keyboard -> Shortcuts: remove
that shortcut. To see what it receives, run it in a terminal with
`ACTION_MENU_DEBUG=1`.

## Notes

- Why a background process, not a Cinnamon shortcut: Cinnamon took over
  200 ms to start a shortcut's command, so a key typed right after the
  Copilot key reached the window underneath instead. And the Copilot key
  can't be held: it sends Shift+Super+F23 (X calls it `XF86TouchpadOff`)
  and lets go of all three after ~160 ms however long you press it.
- Cinnamon grabs Super_L (its menu hotkey), so while the Copilot key is
  down Cinnamon has the keyboard and an ordinary key grab never fires. The
  menu watches XInput2 raw key events instead, which arrive whoever has
  the keyboard, and takes the keyboard as soon as Cinnamon lets go. A key
  pressed before that is read from the raw events.

- The menu registers as a utility window, because Cinnamon fades in only
  normal windows and dialogs. That keeps it instant.
- `wmctrl -lx` fails with `BadWindow` when a window disappears while it lists
  them, such as the menu itself as it closes, so the lookup retries.
- After moving a window, the menu waits until it has arrived before raising it.
  Raising it too early makes Cinnamon switch to the window's old workspace.
