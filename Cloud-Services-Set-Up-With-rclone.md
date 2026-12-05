Part of [[Cloud Services|Cloud-Services]].

## The problem

You want to access a cloud service from your computer while encrypting your files before they leave, so the cloud provider cannot read them. This page explains how gAudit guides you through setting that up with **rclone**. It is one option among several. A service's own client, a third-party app, or your desktop's built-in accounts can also connect cloud storage, and gAudit's Cloud Services report detects those too. gAudit offers a guided setup for rclone because its source code is open, your system keeps it updated, it logs in directly from your computer, and it supports encryption.

## What you can do

Open *Set Up With rclone* alongside the Cloud Services report and choose your cloud provider. The page walks you through the setup step by step and detects your progress, so if you are partway through, it picks up from there.

1. **Install rclone.** If rclone is not installed yet, the page gives you `sudo apt install rclone` to copy, installing it from your distribution's own **software sources** so it stays updated.
2. **Connect your account.** For some services, you need a one-time login token from the provider's website, and the page opens the right address for you. Others, like Dropbox, sign in directly through your browser. You then run `rclone config` in a terminal, with the page listing each question rclone asks and what to answer. gAudit writes nothing to rclone's configuration itself and never sees your token.
3. **Add encryption (optional, recommended).** A second `rclone config` step adds an encrypted layer on top of a folder at the service, using passwords rclone generates for you. **Keep a copy of those passwords somewhere separate from this computer**: without them, nobody can read your files, including you. The provider can still see file sizes, modification times, how many files you have, and that they are encrypted, so this protects your file contents rather than hiding that you use the service.
4. **Mount the folder.** Finally, the page gives you a mount command to copy and run so the service appears as a folder on your computer. You can also let gAudit write a small **service file** that mounts the folder automatically at every login, after reviewing and pressing *Write the File*. The full file contents and destination are shown beforehand, and gAudit only writes a new file and never overwrites an existing one. Without a service file, a manual mount ends when you log out, leaving behind an empty local folder where anything you save stays on your computer unencrypted.

With encryption enabled, one cloud account appears as two folders (called **disks**):

- The **private disk**, such as `Dropbox (private)`, encrypts everything before it leaves your computer.
- The **shareable disk**, such as `Dropbox (shared folder)`, shows the account as it is: the provider can read it, and others can share files with you there.

Each name shows clearly which disk you are saving to. gAudit never moves files between them. When something needs to become private, move it yourself in your file manager. Keep in mind that the provider may retain an older copy for a while afterward.

## Why gAudit works this way

Nothing is written to your system without an explicit choice on your part: gAudit shows what it will write and where first, and nothing happens until you confirm. Because rclone stores your logins and encryption passwords in a reversible format inside its own config file, gAudit reads only the names and types of your entries and keeps no copy of anything else. The service file mounts at login rather than on demand so that the state stays predictable: whenever you are logged in, your cloud folder is mounted and ready.
