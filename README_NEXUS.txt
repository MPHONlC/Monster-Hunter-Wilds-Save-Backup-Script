[size=4][b]What it does[/b][/size]
A small script that copies your Monster Hunter Wilds save to a dated folder before you play. If a save ever corrupts, or Steam Cloud syncs something you did not want, you have a clean copy to go back to. Each backup is a full, separate copy. Versions for Linux (Steam Deck included), macOS and Windows.
Each time you run it, it finds your current save, copies it to a new timestamped folder under your chosen backup location, then starts the game.

MH Wilds keeps its save as a Steam Cloud save, not inside the game folder (2246340 is the Steam app ID):
[list]
[*]Windows: C:\Program Files (x86)\Steam\userdata\<account>\2246340\remote\
[*]Linux: ~/.local/share/Steam/userdata/<account>/2246340/remote/
[*]macOS: ~/Library/Application Support/Steam/userdata/<account>/2246340/remote/
[/list]
The script finds the right account folder for you.

[size=4][b]Key features[/b][/size]
[list]
[*]Backs up every time you press Play when you add it to the game's Steam launch options.
[*]Finds your Steam install (native or Flatpak on Linux) and the save folder.
[*]Copies with robocopy on Windows or rsync on Linux and macOS, and names each backup folder by date and time.
[*]A manual run backs up, then launches the game, and skips the launch if the game is already running.
[*]One line to edit: the backup location.
[/list]
The terminal title reads Monster Hunter Wilds Save Backup Script By APHONIC.

[size=4][b]Installation and getting started[/b][/size]
Requirements: Windows 10 or 11, or Linux, or macOS, with Steam installed. Everything the script uses is built into the system.

[b]Files[/b]
[list]
[*]MH-WILDS_save_backup.bat - Windows
[*]MH-WILDS_save_backup.sh - Linux / Steam Deck
[*]MH-WILDS_save_backup.command - macOS
[/list]

[b]What to edit[/b]
One line, the backup location:
[code]Windows:    set "BACKUP_DIR=%USERPROFILE%\MH-WILDS-Backups"
Linux/macOS: BACKUP_DIR="${BACKUP_DIR:-$HOME/MH-WILDS-Backups}"[/code]
Optional: STEAM_USER_ID (blank = auto-detect), LAUNCH_GAME (1 = start game after a manual backup, 0 = backup only).

[b]How to use it[/b]
Steam launch options, which backs up every time you press Play. Right-click the game, Properties, General, Launch Options:
[code]Windows:    "C:\path\MH-WILDS_save_backup.bat" %command%
Linux/Deck: bash -e "./MH-WILDS_save_backup.sh"; %command%[/code]
On Linux and Steam Deck, put MH-WILDS_save_backup.sh in the game folder first (right-click the game, Manage, Browse local files).

Or run it manually: double-click the .bat on Windows, run bash MH-WILDS_save_backup.sh on Linux, or run bash MH-WILDS_save_backup.command on macOS.

[size=4][b]Restoring a backup[/b][/size]
Close the game, copy the contents of a backup folder back into the ...\2246340\remote\ folder, then start Steam.

[size=4][b]Compatibility[/b][/size]
Steam Deck: works in Desktop Mode.

[size=4][b]Support[/b][/size]
If you'd like to support my work, you can [url=https://buymeacoffee.com/aph0nlc]buy me a coffee[/url].

By APHONIC
