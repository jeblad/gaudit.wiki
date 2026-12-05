Part of [[Cloud Services|Cloud-Services]].

## The problem

**rclone** (a tool for connecting to cloud storage) can display a cloud service as a folder on your computer. This is called **mounting** it. A mount you start manually ends when you log out. Until it is mounted again, that folder is just an ordinary empty folder on your disk: anything you save there stays on your computer, unencrypted, and disappears from view once the cloud folder is mounted over it again. This page covers the small **service file** that mounts an rclone folder automatically each time you log in, as well as rclone services that have nothing mounting them at login.

## What you can do

Open the row in gAudit's **Cloud Services** report for the service file you want to change. The page shows what the file currently does and offers the opposite action: *Switch Off* when it is enabled, or *Switch On* when it is disabled. *Undo* restores the previous state. gAudit runs `systemctl --user` for that single service file under your own account and asks for no password.

Close any file manager windows or apps viewing the folder before switching it off. A mounted folder cannot be unmounted while something is still using it.

An rclone service with nothing configured to mount it at login appears as a **recommendation** (a suggestion rather than a warning). If you want one mounted automatically, use [[Setting Up a Service With rclone|Cloud-Services-Set-Up-With-rclone]], which can create the service file once you confirm.

## Why a row is judged this way

gAudit inspects files named `rclone-*.service` in `~/.config/systemd/user` that run `rclone mount`. For each one, it checks where the service mounts, whether it is **enabled** (set to start at login), and whether that folder is currently mounted according to the system's mount list.

- **Enabled and mounted**: fine.
- **Enabled but not mounted**: a **warning**, which also appears on gAudit's **Home** page, because anything you put in that folder right now stays on your computer unencrypted instead of going to your encrypted mount.
- **Disabled and not mounted**: intentional, so gAudit lists it for information only.
- **Mounted now, but disabled**: a **recommendation**, because it will not mount automatically the next time you log in.

A service file created by gAudit also marks the underlying mount folder read-only while nothing is mounted, so nothing can be saved there by mistake, and cleans up any stale mount left behind before starting again.
