*This page describes gAudit 0.1.x.* Part of [[Cloud Services]].

A **secret** here is a file that holds a key or a password: an SSH or GnuPG key, a password database, a file of stored logins (`.netrc`, `.git-credentials`, AWS keys and the like). Put in a cloud folder, it goes to the service, and with it to whoever can read what is there.

This group lists such files where a cloud service gets them.

## Where the program looks

- **In the folders kept in step on this computer** (Dropbox's, Nextcloud's, OneDrive's and the like), with the same recognition as [[Private Files|Private-Files]]: a key is known by what it looks like inside, not by its name. This is done in the full report and on Home at the *Thorough* level, never at *Quick*, since a large folder takes time. A folder on another disk or a network folder is not searched, since reading it would fetch it over the network.
- **At a service reached through rclone**, only when you ask, on its page: the names of its files outside the encrypted folder, never their content, since reading it would fetch every file. By name alone, the usual names of key files (`id_ed25519`, `*.ppk`, `*.pem`, `*.key`) count too, and the row says it is a guess: an `id_ed25519` may be empty, and a `.pem` may hold only a certificate.

The private disk is not looked in: what is there is encrypted before it leaves.

## How each row is judged

- **A warning** where the provider can read the file.
- **A warning that says it is unclear** where it cannot be told whether the folder is encrypted (Nextcloud, Jottacloud, pCloud outside its Crypto folder).
- **Nothing** where the files are encrypted before they leave (MEGA, Tresorit, rclone's private disk).
- **A recommendation** for a file encrypted with its own password, such as a KeePass database, `pass` entries or a keyring: it holds as well as its password does, and whoever has the file can try passwords against it as many times as they like, so moving it to the private disk is better. Keeping a KeePass database in a cloud folder is common and deliberate, so it is not a warning.

On Home, the warnings are summed up in two rows: those the provider can read, and those where it is unclear.

## What you can do

Move the file out of the cloud folder, or to the private disk, in the file manager. The program moves nothing itself.

A provider often keeps earlier versions and deleted files for a while, so it may have had the file already. Where it holds a key or a password, replacing it (a new key, a changed password) is the way to be sure.
