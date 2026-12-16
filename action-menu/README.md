# action-menu

A small popup action selector for Linux Mint (Cinnamon, X11), opened with the
Copilot key. It is a semi-transparent black box in the middle of the screen;
press one key to pick an action:

| Key | Action                                                                  |
| --- | ----------------------------------------------------------------------- |
| `,` | Switch to workspace 2 and raise the dev kitty window, or open one       |
| `.` | Bring Bitwarden to the current workspace and raise it                   |
| `-` | Bring Obsidian to the current workspace and raise it                    |

Any other key, a click, or switching windows closes it. To add or change actions,
edit `ACTIONS` near the top of `action-menu`.

The dev window is a kitty started with `--class dev-term`, running the `dev`
function from `~/.bashrc`. Bitwarden and Obsidian are Flatpaks; if one isn't
running, the menu starts it.

## Requirements

- `python3-gi` (GTK 3; preinstalled on Mint)
- `wmctrl`
- kitty at `~/.local/bin/kitty`

## Setup

Link the script into `~/bin` and bind it to the Copilot key. The Copilot key
sends Shift+Super+F23, which X reports as `XF86TouchpadOff`.

```sh
mkdir -p ~/bin
ln -s ~/conf-linux/action-menu/action-menu ~/bin/action-menu
```

Then add the shortcut in System Settings -> Keyboard -> Shortcuts -> Custom
Shortcuts, or from the shell (this overwrites custom shortcut slot `custom0`):

```sh
kb=/org/cinnamon/desktop/keybindings
dconf write $kb/custom-keybindings/custom0/name "'Action menu'"
dconf write $kb/custom-keybindings/custom0/command "'$HOME/bin/action-menu'"
dconf write $kb/custom-keybindings/custom0/binding "['<Shift><Super>TouchpadOff']"
dconf write $kb/custom-list "['custom0']"
```

If Cinnamon keeps running an old command, restart it: Alt+F2, `r`, Enter.

## Notes

- The menu registers as a utility window, because Cinnamon fades in only
  normal windows and dialogs. That keeps it instant.
- `wmctrl -lx` fails with `BadWindow` when a window disappears while it lists
  them, such as the menu itself as it closes, so the lookup retries.
- After moving a window, the menu waits until it has arrived before raising it.
  Raising it too early makes Cinnamon switch to the window's old workspace.
