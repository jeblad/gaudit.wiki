Part of [[Cloud Services]].

## The problem

rclone can show a cloud service as a folder on your computer, which is called **mounting** it. A mount you start by hand ends when you log out. Until it is mounted again, the folder is an ordinary empty folder, and whatever you put there stays on your computer, unencrypted, and is hidden when the mount comes back. This page is about the small **service file** that mounts the folder each time you log in, and about the services that rclone reaches but that nothing mounts at login.

## What you can do

Open the row for the service file you want to change. The page shows what the file does now, and its action is the change from the state it is in: *Switch Off* when it is on, *Switch On* when it is off. *Undo* puts it back. The program runs `systemctl --user` for that one file, as you, and asks for no password.

Close any windows that show the folder before you switch it off, since a folder in use is let go only when nothing uses it.

A service rclone reaches with nothing that mounts it at login is a recommendation. If you want one, use [[Setting Up a Service With rclone|Cloud-Services-Set-Up-With-rclone]], which can write the file after you press the button.

## Why a row is judged as it is

The program reads the files named `rclone-*.service` in `~/.config/systemd/user` that run `rclone mount`, finds where each mounts, whether it is **switched on**, which means started at login, and whether the folder is mounted now, from the computer's own list of mounts.

A service file that is on and mounted is fine. One that is on but not mounted is a warning, since what you put in the folder now stays on this computer unencrypted, and the warning reaches Home. One that is off and not mounted is your choice, so it is only stated. One that is mounted now but off is a recommendation, because it will not be mounted at the next login.

A service file made by the program also keeps the folder read-only while nothing is mounted, so nothing is saved there by mistake, and it clears a mount left behind before it starts again.
