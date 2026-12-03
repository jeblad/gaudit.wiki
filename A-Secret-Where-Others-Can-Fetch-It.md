## The problem

A **secret** here is a file that holds a key or a password: an SSH or GnuPG key, a password database, or a file of stored logins such as `.netrc`, `.git-credentials` or AWS keys. Such a file is harmless where only you can read it. It becomes a problem when it lies where others can fetch it, since whoever fetches it can use the key or try the password. This page is about secrets found in such places, and about what to do with them. Where the file lies decides who can fetch it, and the sections below say how it is judged for each place the program looks.

## What you can do

Move the file out of the place others can reach, into a folder that is only yours. In a cloud folder you can instead move it to the private disk, a folder where files are encrypted before they leave, which [[Setting Up a Service With rclone|Cloud-Services-Set-Up-With-rclone]] sets up. The program moves nothing itself, so you do it in the file manager.

Moving the file is not enough when others may already have had it. A provider often keeps earlier versions and deleted files for a while, and on a shared folder you cannot see whether someone fetched the file. For a key or a password, replacing it, with a new key or a changed password, is the only way to be sure.

## Why a file is found and judged as it is

The program finds a key by what it looks like inside, not by its name, so a key that someone renamed is still found. It reads no more of a file than it needs to recognise it, and never shows the content.

### In cloud folders

A cloud service gets every file in a folder that its program keeps in step, and with it whoever can read what is stored there: the provider, and anyone the provider gives access to. The program searches those folders on this computer when the report is made at the *Thorough* level, with the same recognition as [[Private Files|Private-Files]]. It does not do so at *Quick*, since a large folder takes time. A folder on another disk or a network folder is left out, since reading it would fetch it over the network.

At a service reached through rclone, the program looks at file names only, and only when you ask on the service's page, since reading the content would fetch every file. A name such as `id_ed25519`, `*.pem` or `*.key` is a guess: an `id_ed25519` may be empty, and a `.pem` may hold only a certificate. The row says so. The private disk is not searched, because what is there is encrypted before it leaves.

How a row is judged depends on who can read the file. Where the provider can, it is a warning. Where it cannot be told whether the folder is encrypted, as with Nextcloud, Jottacloud, or pCloud outside its Crypto folder, it is a warning that says so. Where the files are encrypted before they leave, as with MEGA, Tresorit and rclone's private disk, there is nothing to say. A file that is encrypted with its own password, such as a KeePass database, `pass` entries or a keyring, is a recommendation only: it holds as long as the password does, but whoever has the file can try passwords against it as often as they like, so the private disk is better. Keeping a KeePass database in a cloud folder is common and deliberate, so it is not a warning. On Home the warnings are summed up in two rows, those the provider can read and those where that is unclear.

### Elsewhere

The same idea applies to folders shared on the local network and to what a file-sharing program offers. There the question is who on the network, or on the internet, can fetch the file.
