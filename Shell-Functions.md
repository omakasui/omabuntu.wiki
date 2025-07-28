Omarell comes with a set of shell functions to simplify common tasks and encapsulate convoluted parameter calls.

## Bash 

- `compress [file.tar.gz]` / `decompress [file.tar.gz]`: Create or expand a tar.gz file.
- `iso2sd [image.iso] [/path/to/sdcard]`: Create a bootable drive on an SD card using the referenced iso file.
- `webm2mp4 [movie.webm]`: Turn the .webm movie recordings produced by Gnome's screen recording tool into a mp4 file that's easier to share online using ffmpeg.
- `web2app [Name] [URL] [URL to PNG icon]`: Create a .desktop file for a web app that can then be started with wofi easily.
- `web2app-remove [Name]`: Remove the .desktop file you've previously created for a web app.
- `app2folder [app.desktop] [folder name]`: Move an app to a named folder.
- `app2folder-remove [app.desktop] [folder name]`: Remove an app to a named folder.
- `refresh-xcompose`: Restarts fcitx5 to pickup changes made to ~/.XCompose to add new emojis or other auto completions.

## Omarell
 
- `omarell`: Shows all Omarell features
- `omarell version`: Shows the current version of Omarell and checks for new updates
- `omarell update`: Updates Omarell and tracks migrations
- `omarell update --system`: Updates Ubuntu and cleans up orphaned packages
- `omarell update --firmware`: Updates the firmware
- `omarell theme`: Interactively selects a new theme
- `omarell theme [theme folder name]`: Updates the theme using the selected theme
- `omarell apps install`: Interactively selects an app to install
- `omarell apps install [app]`: Installs the selected application
- `omarell apps uninstall`: Interactively selects an app to uninstall
- `omarell apps install [app]`: Uninstalls the selected application