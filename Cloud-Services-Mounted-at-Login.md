*This page describes gAudit 0.1.x.* Part of [[Cloud Services]].

rclone can show a cloud service as a folder on your computer. Connecting it is called **mounting**. A mount started by hand ends when you log out, and until it is mounted again, the folder is an ordinary empty folder: what you put there stays on your computer, unencrypted, and is hidden once the mount comes back. So a small **service file** (a systemd user unit) can mount it each time you log in.

This group lists those service files, and the services rclone reaches that nothing mounts.

## Where the program looks

The service files named `rclone-*.service` in `~/.config/systemd/user` that run `rclone mount`, where each mounts, whether it is **switched on** (started at login), and whether the folder is mounted now, from the computer's list of mounts.

## How each row is judged

- **Fine** when it is switched on and mounted.
- **A warning** when it is switched on but not mounted: what is put in the folder now stays on this computer, unencrypted. This also reaches Home.
- **Said, not warned about,** when it is switched off and not mounted: that is your choice.
- **A recommendation** when it is mounted now but switched off: it will not be mounted at the next login.
- **A recommendation** when rclone reaches a service but nothing mounts it at login.

## Switching one on or off

Each row leads to a page for that service file. Its action is the change from the state the file is in: *Switch Off* when it is on, *Switch On* when it is off. *Undo* puts it back. The program runs `systemctl --user` for that one file, as you, and asks for no password. Close windows that show the folder before switching it off: a folder in use is let go only when nothing uses it.

A service file the program makes also keeps the folder **read-only** while nothing is mounted, so nothing is saved there by mistake, and clears a mount left behind before it starts again.
