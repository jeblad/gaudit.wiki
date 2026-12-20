## The problem

A [[secret|Glossary#secret]] here is any file holding a cryptographic key or password: an SSH or GnuPG key, a password database, or a file of saved logins such as `.netrc`, `.git-credentials`, or AWS keys. Such a file is harmless in a folder only you can read. It becomes a risk when it sits somewhere others can fetch it, because anyone who obtains it can use the key or try to unlock the password. This page explains how gAudit finds secrets in shared or synced locations, what it reports, and what you should do with them. Who can fetch a file depends on where it is stored, as detailed below.

## What you can do

Move the file out of the shared or synced location into a folder that only you can access. Inside a cloud folder, you can instead move it to your [[private disk|Glossary#private-disk]]. This is an encrypted folder set up with **rclone**, where files are encrypted before leaving your computer (see [[Setting Up a Service With rclone|Cloud-Services-Set-Up-With-rclone]]). gAudit never moves files itself, so move it using your file manager.

Moving the file is not enough if others may already have seen it. Cloud providers often retain previous file versions and recently deleted files for a while, and in a shared folder you cannot tell whether someone already copied the file. For a key or password, replacing it is the only way to be sure. Generate a new key or change the password.

## How gAudit finds and evaluates secrets

gAudit detects keys by inspecting the structure of a file's contents rather than its name, so a renamed key is still caught. It reads only as much of a file as needed to recognize a key, and never displays the file's contents.

### In cloud folders

A **cloud service** receives every file placed inside a synced folder. Those files are then accessible to the cloud provider and anyone the provider shares access with. gAudit searches your local cloud folders when running at the *Thorough* [[report level|Glossary#report-level]] (chosen in gAudit's header bar), using the same key detection as [[Private Files|Private-Files]]. It skips them at *Quick*, since scanning large folders takes time. Folders on external disks or network mounts are skipped too, because reading them would pull files down over the network.

For a service accessed through rclone, gAudit checks file names only. It does this only when you ask on that service's page, since reading file contents would download every file. Matching names like `id_ed25519`, `*.pem`, or `*.key` is only a best guess: an `id_ed25519` file might be empty, and a `.pem` file might hold only a public certificate. The encrypted private disk is not searched, since its contents are encrypted before leaving your computer.

How a finding is graded depends on who can read the file:

- **Provider can read it** (such as unencrypted Dropbox, Google Drive, or OneDrive folders): a **warning**.
- **Encryption is unclear or optional** (such as Nextcloud, Jottacloud, or pCloud outside its Crypto folder): a **warning** stating that encryption cannot be confirmed.
- **Encrypted before leaving your computer** (such as MEGA, Tresorit, and rclone's private disk): nothing to report.
- **Password-protected files** (such as a KeePass database, `pass` store, or keyring): a **recommendation** (a note rather than a warning). Its encryption holds as long as your master password does, though anyone holding the file can test password guesses against it offline. An encrypted private disk is therefore still safer. Keeping a KeePass database in a cloud folder is often a deliberate choice, which is why gAudit does not make it a warning.

On gAudit's **Home** page, warnings are summarized in up to two rows: files the provider can read, and files where encryption is unclear.

### Elsewhere

The same principle applies to folders shared on your local network or served by a file-sharing program. There, the question is who on the local network, or on the internet, can fetch the file.
