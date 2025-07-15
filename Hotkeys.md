Omarell comes with a carefully crafted set of keyboard shortcuts designed to boost your productivity. These shortcuts are configured during installation and can be customized later.

> **Note**: Many of these shortcuts are inspired by and derived from the [Omakub configuration](https://manual.omakub.org/1/read/29/hotkeys/). Omarell builds upon this foundation with additional customizations.

## Categories

- [Navigation](#navigation)
- [Tiling](#tiling)
- [Application windows](#application-windows)
- [Screenshots](#screenshots)
- [Terminal](#terminal)
- [File Manager](#file-manager)
- [Neovim (w/ lazyvim)](#neovim-w-lazyvim)
- [Quick Emoji](#quick-emoji)

## Navigation

| Shortcut              | Action                | Description                          |
| --------------------- | --------------------- | ------------------------------------ |
| `Super + Space`       | Type app to launch    | Quick application launcher (`wofi`)  |
| `Super + A`           | See all apps          | View all installed applications      |
| `Super + W`           | Close app             | Close the current application        |
| `Super + 1-6`         | Jump to workspace     | Switch to workspace 1 - 6            |
| `Shift + Super + 1-6` | Move app to workspace | Move current app to workspace 1 - 6  |
| `Alt + 1-6`           | Jump to dock app      | Switch to pinned application in dock |
| `Ctrl + 1-6`          | Jump to browser tab   | Switch to browser tab by number      |

> **Note**: Omarell uses 6 fixed workspaces instead of dynamic mode for better organization.

## Tiling

| Shortcut            | Action                  | Description                                |
| ------------------- | ----------------------- | ------------------------------------------ |
| `F11`               | Go full screen          | Complete fullscreen mode                   |
| `Shift + F11`       | Go full screen w/ title | Fullscreen with title bar visible          |
| `Super + Left`      | Fill left half          | Snap window to left half of screen         |
| `Super + Right`     | Fill right half         | Snap window to right half of screen        |
| `Super + Up`        | Fill full screen        | Maximize window to full screen             |
| `Super + T`         | Tiling overlay          | Show tiling overlay for window positioning |
| `Super + Shift + T` | Tiling settings         | Open tiling configuration settings         |
| `Super + T W S`     | Fill center vertical    | Position window in center vertical area    |
| `Super + T Q A`     | Fill left vertical      | Position window in left vertical area      |
| `Super + T E D`     | Fill right vertical     | Position window in right vertical area     |
| `Super + T Q Q`     | Fill upper left         | Position window in upper left quadrant     |
| `Super + T A A`     | Fill lower left         | Position window in lower left quadrant     |

## Application windows

| Shortcut            | Action         | Description                                          |
| ------------------- | -------------- | ---------------------------------------------------- |
| `Super + W`         | Close Window   | Close window/application                             |
| `Alt + Space`       | Reveal Options | Show window options (including Undecorate title bar) |
| `Super + Backspace` | Begin Resize   | Start resizing undecorated windows                   |

### Screenshots

| Shortcut       | Action           | Description                         |
| -------------- | ---------------- | ----------------------------------- |
| `Print`        | GNOME Screenshot | Default GNOME screenshot tool       |
| `Ctrl + Print` | Flameshot        | Advanced screenshot with annotation |

## Terminal

| Shortcut       | Action                    | Description                            |
| -------------- | ------------------------- | -------------------------------------- |
| `Ctrl + G P R` | New vertical pane         | Create a new vertical pane in Zellij   |
| `Ctrl + G P D` | New horizontal pane       | Create a new horizontal pane in Zellij |
| `Alt + Arrow`  | Navigate panes (and tabs) | Move between panes and tabs            |
| `Alt + =`      | Expand pane               | Increase current pane size             |
| `Alt + -`      | Shrink pane               | Decrease current pane size             |
| `Ctrl + G T N` | New tab                   | Create a new tab in Zellij             |
| `Ctrl + G T R` | Rename tab                | Rename the current tab                 |
| `Ctrl + G O D` | Suspend session           | Suspend the current Zellij session     |
| `Ctrl + G O W` | Resume a session          | Resume a suspended Zellij session      |
| `Ctrl + G S E` | Edit scroll history       | Open scroll history for editing        |
| `Ctrl + R`     | Reveal command history    | Show command history in terminal       |

See the [Zellij manual](https://zellij.dev/documentation/keybinding-presets) to learn all the keybindings.

## File Manager

| Shortcut    | Action       | Description                    |
| ----------- | ------------ | ------------------------------ |
| `Ctrl + L`  | Go to path   | Navigate directly to a path    |
| `Space`     | Preview file | Preview file (arrows navigate) |
| `Backspace` | Go back      | Go back one folder             |

## Neovim (w/ lazyvim)

### Navigation

| Shortcut            | Action                          | Description                       |
| ------------------- | ------------------------------- | --------------------------------- |
| `Space`             | Show command options            | Display available command palette |
| `Space Space`       | Open file via fuzzy search      | Quick file finder/opener          |
| `Space E`           | Toggle sidebar                  | Show/hide file explorer sidebar   |
| `Space G G`         | Show git controls               | Open Git integration panel        |
| `Space S G`         | Search file content             | Search within files (live grep)   |
| `Ctrl + W W`        | Jump between sidebar and editor | Toggle focus between panels       |
| `Ctrl + Left/Right` | Change size of sidebar          | Resize sidebar width              |
| `Shift + H`         | Go to left file tab             | Navigate to previous tab          |
| `Shift + L`         | Go to right file tab            | Navigate to next tab              |
| `Space B D`         | Close file tab                  | Close current file tab            |

### While in sidebar

| Shortcut    | Action                       | Description                             |
| ----------- | ---------------------------- | --------------------------------------- |
| `A`         | Add new file in parent dir   | Create a new file in parent directory   |
| `Shift + A` | Add new subdir in parent dir | Create a new subdirectory in parent     |
| `D`         | Delete highlighted file/dir  | Delete the selected file or directory   |
| `M`         | Move highlighted file/dir    | Move the selected file or directory     |
| `R`         | Rename highlighted file/dir  | Rename the selected file or directory   |
| `?`         | Show help for all commands   | Display help for all available commands |

[See all the Neovim hotkeys configured by LazyVim.](https://www.lazyvim.org/keymaps)

## Quick Emoji

| Shortcut       | Emoji | Description |
| -------------- | ----- | ----------- |
| `CapsLock M S` | 😄    | smile       |
| `CapsLock M C` | 😂    | cry         |
| `CapsLock M L` | 😍    | love        |
| `CapsLock M V` | ✌️    | victory     |
| `CapsLock M H` | ❤️    | heart       |
| `CapsLock M Y` | 👍    | yes         |
| `CapsLock M N` | 👎    | no          |
| `CapsLock M F` | 🖕    | fuck        |
| `CapsLock M W` | 🤞    | wish        |
| `CapsLock M R` | 🤘    | rock        |
| `CapsLock M K` | 😘    | kiss        |
| `CapsLock M E` | 🙄    | eyeroll     |
| `CapsLock M P` | 🙏    | pray        |
| `CapsLock M D` | 🤤    | drool       |
| `CapsLock M M` | 💰    | money       |
| `CapsLock M X` | 🎉    | xellebrate  |
| `CapsLock M 1` | 💯    | 100%        |
| `CapsLock M T` | 🥂    | toast       |
| `CapsLock M O` | 👌    | ok          |
| `CapsLock M G` | 👋    | greeting    |
| `CapsLock M A` | 💪    | arm         |
| `CapsLock M B` | 🤯    | blowing     |
