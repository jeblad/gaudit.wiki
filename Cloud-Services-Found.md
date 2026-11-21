*This page describes gAudit 0.1.x.* Part of [[Cloud Services]].

This group lists the programs that keep a folder in step with a cloud service, and what is known about each: where the folder is, whether the files are encrypted before they leave, and which country's law the provider is under.

## Where the program looks

It reads each program's own settings files, and never starts the program itself.

| Program | Service | Where it looks |
|---|---|---|
| Dropbox | Dropbox | `~/.dropbox/info.json`, each account's folder |
| Nextcloud | Nextcloud | `~/.config/Nextcloud/nextcloud.cfg`, also as a Flatpak |
| ownCloud | ownCloud | `~/.config/ownCloud/owncloud.cfg` |
| the `onedrive` client | OneDrive | `~/.config/onedrive/config`, its `sync_dir`, else `~/OneDrive` |
| Insync | Google Drive, OneDrive, Dropbox | `~/Insync/<account>/<service>` |
| pCloud | pCloud | its mount at `~/pCloudDrive` |
| MEGAsync | MEGA | its usual folders, `~/MEGA` and `~/MEGAsync` |
| Tresorit | Tresorit | whether it is installed |
| jotta-cli | Jottacloud | whether it is installed |
| rclone | any it reaches | `~/.config/rclone/rclone.conf`, each setup's name and type only, and its mounts |

Of rclone's settings, only each setup's name and kind are read, never the rest, which holds the logins and passwords. If those settings are themselves encrypted, nothing is read, and the report says so.

**What is not seen.** MEGAsync's settings are encrypted, so only its usual folders can be found, and it may use another. Tresorit and jotta-cli keep their folders where the program cannot read it, so only that they are installed is said. A program not in the table, or one set up in another place, is not found at all.

## How each row is judged

- **A warning** when the provider can read the files: the service does not encrypt them before they leave (Dropbox, Google Drive and OneDrive for personal accounts, ownCloud).
- **A warning** when the program's login goes through its maker's own web service, or how it is made is not documented: that web service could then reach your files too.
- **A warning that says it is unclear** when encryption is optional or not known (Nextcloud, where it can be switched on per folder; Jottacloud, not confirmed).
- **A recommendation** when the system does not keep the program up to date (pCloud ships only an AppImage).
- **Fine** when the files are encrypted before they leave: rclone's private disk, MEGA, Tresorit.

With rclone, **each disk is judged for itself**. The private disk counts as encrypted. The shareable disk is judged like any folder of that service, because a provider can read what is on it, whatever encryption is set up beside it. A setup that is not connected (not **mounted**) counts as encrypted when an encryption is set up over it.

What is said of a service rests on its own documentation, checked by hand. Never reputation or lawsuits: they say nothing about who can read the files today.

On Home, each warning is one row, with the reason.
