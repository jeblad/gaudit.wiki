## What Shared Folders checks

gAudit checks what this computer shares with others on the local network, which sharing services are enabled or can be started, whether shared files are kept in one place, and—at the *Thorough* [[report level|Glossary#report-level]]—whether any [[secrets|Glossary#secret]] sit in shared or shareable folders. The check runs as your user and changes nothing on its own. Where a sharing service is on or can be started, gAudit offers to lock it until needed, after you confirm. How a service shares a folder (Samba's shares, for example) is set in that service, and the page says where; gAudit does not change it, since a share may be meant.

## The problem it addresses

A sharing service is easy to turn on once and forget. Anyone on the same network—at home, at work, or in a café—can then reach what it shares, sometimes without a password and sometimes with permission to change or delete files. Keeping everything meant for others inside one dedicated folder helps you see at a glance what is exposed, whereas scattered folders named like sharing folders can go unnoticed and accidentally share sensitive files if a service is switched on later.

## The folder for sharing and services

- **One folder for sharing**: Your user folder settings usually designate one directory (typically `~/Public`) as the folder for sharing. Other folders or links in your home directory with a name the folder for sharing has had in some language are reported as a [[recommendation|Glossary#recommendation]], since they make it unclear which one is in use. Such a folder is often left over from a change of language. Where nothing stands in the way, gAudit can move its contents into the folder in use and then remove it, only while it is empty. Nothing already there is replaced, and no file is deleted.
- **Services and locks**: Any sharing service currently running or set to start with the computer is a [[warning|Glossary#warning]], along with facts on whether others on the local network can open files without a password or modify them. Services that are off now but can still be started by another program are a recommendation to [[lock|Glossary#locked]] (mask) them until needed. See [[Locked Until Needed|Locked-Until-Needed]].
- **Secrets in shared folders**: At the *Thorough* **report level** (chosen in the [[header bar|Glossary#header-bar]]), gAudit scans folders for sharing for keys, password stores, and login files. See [[A Secret Where Others Can Fetch It|A-Secret-Where-Others-Can-Fetch-It]] for what counts as a secret and why moving and replacing it matters.

## What the report covers

- **The Folder for Sharing** ([[The Folder for Sharing|Shared-Folders-The-Folder-for-Sharing]]): Shows the folder configured in your user folder settings, whether it exists, or whether sharing in those settings is unset or switched off.
- **Folders That Look Like It** ([[The Folder for Sharing|Shared-Folders-The-Folder-for-Sharing]]): Lists folders or links in your home directory that match sharing-folder names in English or other languages, with their item count.
- **Shared on the Local Network**: Folders currently shared by Samba, GNOME Sharing, Media Sharing (Rygel), MiniDLNA, NFS, `rsync`, Netatalk, or Apache, and who can read or change their files.
- **Web Servers You Started**: Temporary local web servers running from your user session and which folder they serve to the network.
- **GNOME Sharing**: GNOME's built-in WebDAV sharing, whether it is locked, how many networks it is switched on for, and whether a password is required.
- **Media Sharing (DLNA)**: GNOME Media Sharing (Rygel) and MiniDLNA, noting when they share media folders outside your sharing folder without a password.
- **Bluetooth**: How files sent over Bluetooth are taken in. GNOME takes a file only while the Bluetooth page in Settings is open, so nothing waits to be locked; Blueman, while it runs, has a receiver of its own.
- **Other Servers**: Other network file servers (`ksmbd`, `rsync`, Netatalk, Apache) that start with the computer or remain unlocked.
- **FTP**: Installed FTP servers, whether they start with the computer, allow anonymous logins, or send account passwords unencrypted without TLS.
- **NFS**: Exported NFS folders, which computers can reach them, whether files can be changed, whether remote `root` keeps privileges, and whether Kerberos is used.
- **How Samba Is Set Up**: Flags Samba settings such as obsolete SMB1 support or included external configuration files.
- **Secrets in Folders for Sharing**: Shown at the *Thorough* **report level**; flags secrets in actively shared folders (a warning) or unshared folders for sharing (a recommendation).
