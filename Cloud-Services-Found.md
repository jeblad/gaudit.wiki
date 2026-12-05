Part of [[Cloud Services|Cloud-Services]].

## The problem

Any folder synced by a cloud client leaves your computer, and its contents can be read by whoever has access at the service. This page explains the cloud clients and folders gAudit finds, and what it knows about who can read each one. Other issues in the Cloud Services report have their own pages.

## What you can do

Start by reviewing the list and asking yourself whether you meant each of those folders to leave your computer. For folders where the cloud provider can read the files, decide what belongs there. Keep passwords and keys out of them, as explained in [[A Secret Where Others Can Fetch It|A-Secret-Where-Others-Can-Fetch-It]]. If you want a cloud folder that stays private, you can set up encryption with **rclone** to create a private disk whose files are encrypted before leaving your computer: see [[Setting Up a Service With rclone|Cloud-Services-Set-Up-With-rclone]]. That is one option among several, and gAudit does not recommend any particular client.

A row can also warn about how a client logs in. Some clients sign in through their developer's own web service, meaning the login passes through them and the developer could reach your files too. When a client does not document how its login works, gAudit treats it as unsafe and states that it is undocumented. It never claims wrongdoing without proof. Check the client's documentation, or use one that connects directly to your provider.

A client that your system does not keep up to date is a weak spot for software that sends your files off the computer. Using an **AppImage** (a standalone program file you download and run manually) is one example, and gAudit advises against it here. Because this check cannot see how old an AppImage is, it points out the client and recommends switching to an automatically updated source. AppImages are convenient because there is nothing to install and one file runs on most systems. But nothing checks or updates them for you. They bundle their own copies of libraries, which quietly grow old, and they run with all your user permissions without a **sandbox** (an isolation boundary). Some can update themselves, but only if you remember to trigger it. A program that uploads your files is a poor place to miss a security fix; pCloud, which ships only as an AppImage, is one example. The [[AppImage]] check finds AppImages on your computer and shows how old each one is. If your service also offers a package from your distribution, its own **software source**, a **Flatpak**, or a **snap**, choose that instead.

## Why a row is judged this way

gAudit reads each sync client's own settings files directly and never starts the client:

| Program | Service | Where gAudit looks |
|---|---|---|
| Dropbox | Dropbox | `~/.dropbox/info.json`, each account's folder |
| Nextcloud | Nextcloud | `~/.config/Nextcloud/nextcloud.cfg`, also as a Flatpak |
| ownCloud | ownCloud | `~/.config/ownCloud/owncloud.cfg` |
| the `onedrive` client | OneDrive | `~/.config/onedrive/config` (`sync_dir`), otherwise `~/OneDrive` |
| Insync | Google Drive, OneDrive, Dropbox | `~/Insync/<account>/<service>` |
| pCloud | pCloud | its mount at `~/pCloudDrive` |
| MEGAsync | MEGA | its usual folders, `~/MEGA` and `~/MEGAsync` |
| Tresorit | Tresorit | whether it is installed |
| jotta-cli | Jottacloud | whether it is installed |
| rclone | any it reaches | `~/.config/rclone/rclone.conf` (each setup's name and type only) and its mounts |

From rclone's settings, gAudit reads only each entry's name and type. It never reads the rest of the file, which holds your logins and passwords. If `rclone.conf` is encrypted, nothing is read from it, and the report says so. MEGAsync's settings are encrypted too, so gAudit only checks its default folders and may miss a custom folder. Tresorit and `jotta-cli` keep their folder paths where gAudit cannot read them, so it reports only that they are installed.

A row is a **warning** when the provider can read the files, which is the case whenever a service does not encrypt them before upload. That applies to Dropbox, Google Drive, personal OneDrive accounts, and ownCloud. Where encryption is optional or unconfirmed, the warning says it is unclear. This applies to Nextcloud (which supports encryption per folder) and Jottacloud (where end-to-end encryption has not been confirmed). A row is marked fine when files are encrypted before leaving your computer: rclone's private disk, MEGA, and Tresorit. On gAudit's **Home** page, each warning appears as one row with the reason.

With rclone, each disk is evaluated on its own. The private disk counts as encrypted. The shareable disk is judged like any unencrypted folder for that service, because the provider can read what you put there even if an encrypted disk exists alongside it. A configured remote that is not currently mounted still counts as encrypted if encryption is configured on top of it.

What gAudit says about a service is based on its published documentation, verified manually. It never relies on reputation or past lawsuits, which say nothing about who can read your files today.
