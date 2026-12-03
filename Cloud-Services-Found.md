Part of [[Cloud Services]].

## The problem

A folder that a cloud program keeps in step leaves your computer, and what is in it can be read by whoever can read it at the service. This page is about the programs and folders the report found, and about what is known of who can read each. It covers what to do about a row that warns of this, and not the other problems in the report, which have their own pages.

## What you can do

Start by looking at the list and asking whether you meant each of these folders to leave the computer. Then decide what you keep in the ones where the provider can read the files, and keep passwords and keys out of them, which [[A Secret Where Others Can Fetch It|A-Secret-Where-Others-Can-Fetch-It]] explains. If you want a folder that is private, you can set up encryption with rclone, which makes a private disk whose files are encrypted before they leave: see [[Setting Up a Service With rclone|Cloud-Services-Set-Up-With-rclone]]. That is one way among several, and the program recommends no particular client.

A row can also warn about how a program logs in. Some clients log in through their maker's own web service, so the login is made there, and the maker could then reach your files too. Where it is not documented how the login is made, the program takes it as not safe, and says only that it is not documented, never that something wrong is done. Look at the client's own documentation, or use a client that logs in straight to the provider.

A client that the system does not keep up to date is a weak point in a program that sends your files out of the computer. An **AppImage** is such a client, and the program advises against using one for this. This report cannot see how old the file is, so it only points the client out, and recommends that you change to a source that is kept up to date. An AppImage is a single file that you download and run, which is why it is tempting: nothing to install, and it works on most systems. The price is that nothing keeps it updated or checks it for you. It carries its own copies of the libraries it needs, and those grow old without anyone noticing, and it runs with all your rights, with no sandbox around it. Some can update themselves, but only if you remember to run that. A program that sends your files out of the computer is a poor place to miss a security fix. pCloud, which ships only an AppImage, is one example. The [[AppImage]] check finds AppImages on your computer and says how old each is. Where a service also offers a package from your distribution, from its own software source, or a Flatpak or snap, take that instead.

## Why a row is judged as it is

The program reads each program's own settings files, and never starts the program:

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

Of rclone's settings, only each setup's name and kind are read, never the rest, which holds the logins and passwords. If those settings are themselves encrypted, nothing is read, and the report says so. MEGAsync's settings are encrypted, so only its usual folders can be found, and it may use another. Tresorit and jotta-cli keep their folders where the program cannot read it, so only that they are installed is said.

A row is a warning when the provider can read the files, which is the case when the service does not encrypt them before they leave. That holds for Dropbox, Google Drive and OneDrive on personal accounts, and for ownCloud. Where encryption is optional or not known, as with Nextcloud, which can encrypt per folder, and Jottacloud, where it has not been confirmed, the warning says that it is unclear. A row is fine when the files are encrypted before they leave: rclone's private disk, MEGA and Tresorit. On Home, each warning is one row, with the reason.

With rclone, each disk is judged for itself. The private disk counts as encrypted. The shareable disk is judged like any folder of that service, because a provider can read what is on it, whatever encryption is set up beside it. A setup that is not connected, which is to say not mounted, counts as encrypted when an encryption is set up over it.

What is said of a service rests on its own documentation, checked by hand. It never rests on reputation or lawsuits, which say nothing about who can read the files today.
