Omarell comes with a carefully crafted set of keyboard shortcuts designed to boost your productivity. These shortcuts are configured during installation and can be customized later.

> **Note**: Many of these shortcuts are inspired by and derived from the [Omakub configuration](https://manual.omakub.org/1/read/29/hotkeys/). Omarell builds upon this foundation with additional customizations.

## Categories

- [Window Management](#window-management)
- [Launching Apps](#launching-apps)
- [Notifications](#notifications)
- [Screenshots](#screenshots)
- [Appearance](#appearance)
- [File Manager](#file-manager)
- [Neovim (w/ lazyvim)](#neovim-w-lazyvim)
- [Quick Emoji](#quick-emoji)
- [Quick Completions](#quick-completions)

> **Note**: Omarell uses 6 fixed workspaces instead of dynamic mode for better organization. Alt+number shortcuts for dock apps have been removed.

| Hotkey                  | Function                                       |
| ----------------------- | ---------------------------------------------- |
| `Super + Space`         | App launcher                                   |
| `Super + W`             | Close window                                   |
| `Super + 1-6`           | Jump to workspace 1-6                          |
| `Shift + Super + 1-6`   | Move window to workspace 1-6                   |
| `F11`                   | Fullscreen                                     |
| `Shift + F11`           | Fullscreen with title bar                      |
| `Super + Arrow`         | Move focus to window in direction of arrow     |
| `Shift + Super + Arrow` | Swap window with another in direction of arrow |
| `Ctrl + Super + Arrow`  | Move window in direction of arrow              |
| `Super + =`             | Resize left increase                           |
| `Super + -`             | Resize left decrease                           |
| `Shift + Super + =`     | Resize right increase                          |
| `Shift + Super + -`     | Resize right decrease                          |
| `Super + V`             | Toggle float                                   |

## Launching Apps

| Hotkey                   | Function             |
| ------------------------ | -------------------- |
| `Super + Return`         | Terminal (alacritty) |
| `Super + Shift + Return` | Gnome Terminal       |
| `Super + B`              | Web Browser          |
| `Super + F`              | File Manager         |
| `Super + N`              | NeoVim               |
| `Super + T`              | Activity (btop)      |
| `Super + D`              | Docker (lazydocker)  |
| `Super + Shift + S`      | Gnome Settings       |
| `Super + Shift + T`      | Forge preferences    |
| `Super + O`              | Omarell menu         |

## Notifications

| Hotkey      | Function            |
| ----------- | ------------------- |
| `Super + M` | Toggle message tray |
| `Super + ,` | Focus notification  |

## Screenshots

| Hotkey         | Function             |
| -------------- | -------------------- |
| `Print`        | GNOME Screenshot     |
| `Ctrl + Print` | Flameshot (annotate) |

## Appearance

| Hotkey                         | Function        |
| ------------------------------ | --------------- |
| `Super + Ctrl + Space`         | Next Background |
| `Super + Shift + Ctrl + Space` | Theme Launcher  |
| `Shift + AudioPlay`            | Next Track      |

> **Note**: Background images live in ~/.config/omarell/current/backgrounds. You can put more there to cycle through.

## File Manager

| Hotkey      | Function     |
| ----------- | ------------ |
| `Ctrl + L`  | Go to path   |
| `Space`     | Preview file |
| `Backspace` | Go back      |

## Neovim (w/ lazyvim)

### Navigation

| Hotkey              | Function            |
| ------------------- | ------------------- |
| `Space`             | Command palette     |
| `Space Space`       | Fuzzy file search   |
| `Space E`           | Toggle sidebar      |
| `Space G G`         | Git controls        |
| `Space S G`         | Search file content |
| `Ctrl + W W`        | Jump sidebar/editor |
| `Ctrl + Left/Right` | Resize sidebar      |
| `Shift + H`         | Previous tab        |
| `Shift + L`         | Next tab            |
| `Space B D`         | Close file tab      |

### While in sidebar

| Hotkey      | Function      |
| ----------- | ------------- |
| `A`         | Add file      |
| `Shift + A` | Add directory |
| `D`         | Delete        |
| `M`         | Move          |
| `R`         | Rename        |
| `?`         | Show help     |

[See all the Neovim hotkeys configured by LazyVim.](https://www.lazyvim.org/keymaps)

## Quick Emoji

| Hotkey         | EM  | Clue       |
| -------------- | --- | ---------- |
| `CapsLock M S` | 😄  | smile      |
| `CapsLock M C` | 😂  | cry        |
| `CapsLock M L` | 😍  | love       |
| `CapsLock M V` | ✌️  | victory    |
| `CapsLock M H` | ❤️  | heart      |
| `CapsLock M Y` | 👍  | yes        |
| `CapsLock M N` | 👎  | no         |
| `CapsLock M F` | 🖕  | fuck       |
| `CapsLock M W` | 🤞  | wish       |
| `CapsLock M R` | 🤘  | rock       |
| `CapsLock M K` | 😘  | kiss       |
| `CapsLock M E` | 🙄  | eyeroll    |
| `CapsLock M P` | 🙏  | pray       |
| `CapsLock M D` | 🤤  | drool      |
| `CapsLock M M` | 💰  | money      |
| `CapsLock M X` | 🎉  | xellebrate |
| `CapsLock M 1` | 💯  | 100%       |
| `CapsLock M T` | 🥂  | toast      |
| `CapsLock M O` | 👌  | ok         |
| `CapsLock M G` | 👋  | greeting   |
| `CapsLock M A` | 💪  | arm        |
| `CapsLock M B` | 🤯  | blowing    |

## Quick Completions

| Hotkey                 | Completion                       |
| ---------------------- | -------------------------------- |
| `CapsLock Space Space` | — (mdash)                        |
| `CapsLock Space N`     | Your name (as entered on setup)  |
| `CapsLock Space E`     | Your email (as entered on setup) |
