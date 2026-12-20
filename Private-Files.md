**Private Files** is a check in gAudit that looks for passwords, keys, and similar files that someone other than you can read.

On Linux, every file and folder has **permissions**: rules saying who may read it, change it, or, for a folder, open it. Permissions are set separately for the owner (usually you), for a **group** of accounts, and for everyone else on the computer. A file with overly open permissions can be read by every account on the system, including accounts used by background programs and services, without anyone noticing.

*The aim:* what only you should read, only you can read. Fixing an exposed file takes a single click without ever costing you a file.

## What it looks for

- **Keys and credentials**: SSH and GnuPG keys (used to log in to other computers, sign, or encrypt), and credential files for common tools (`.netrc`, `.pgpass`, `.git-credentials`, `.my.cnf`, AWS, Kubernetes, Docker, GitHub's `gh`, rclone, and others);
- **Password stores and keyrings**: `pass`, KWallet, GNOME Keyring, the NSS certificate and key database, and GNOME Remote Desktop's key;
- **Browser and mail password files**: Firefox, Thunderbird, and Chromium-based browsers, including when installed as a Flatpak or snap;
- **Private keys anywhere** (in the thorough search): files recognized by the structure of a key inside them, not merely by a keyword or file name.

gAudit reports where a file is, its permissions, and who can reach it. It **never reads out or displays the contents**.

## What "can be reached" means

The program asks: can anyone else read this file, taking into account every folder along the path to it? A file that looks readable on its own, sitting inside a folder only you can open, is fine because no one else can enter the folder.

Your **own private group** counts as you. Many Linux distributions (including Ubuntu) give each user a private group with no other members and make new files readable to that group by default. Those files are not reachable by anyone else.

A file that others can reach is a **warning**, grouped by who can reach it: other groups, or every account on the computer. Files only you can read are normal and are not listed as problems.

Two folders follow stricter rules because their own tools insist on them: **`~/.ssh`** and **`~/.gnupg`** must have the exact permissions SSH and GnuPG require, or those tools will refuse to run or warn you. Your **home folder** must also not be writable by others: anyone who can write there can alter what your programs load when they start.

## Quick checks and the thorough search

At the *Quick* [[report level|Glossary#report-level]] (the default), gAudit checks only the usual places where keys and passwords are kept. That is fast, and the report says so.

At the *Thorough* level, the check also searches your entire home folder and any extra folders you add under **Parameters** on the Private Files page:

- **Folders on another disk or on the network.** Locations your file manager already knows (bookmarks and mounted disks) are added automatically, and you can remove any of them from the list.
- **Caches and program code** (such as `.git` and `node_modules`) are skipped by default, since they are rebuilt automatically. *Search Caches Too* includes cache folders in the scan. The report always states how many cache folders were skipped.
- **Read Files Up To** sets the maximum file size whose beginning is read to look for keys. Larger files are judged by name only.
- **Long searches** report how many files and folders they have checked and where they currently are, and ask after ten minutes whether to keep going. A search that stops early says so and names any folders that were especially large or slow.

Findings on a **network folder** are marked uncertain: the permissions visible on your computer may differ from the access rules enforced by the server.

*What you can do:* run the thorough search now and then, especially after copying files from another computer or restoring a backup. Old copies of a home folder are a common place to leave keys that others can read.

## Fixing it

Each finding that others can reach opens its own fix page, **Make It Private**, showing the exact command to copy: `chmod go-rwx` for a file (removing read, write, and execute permissions for the group and everyone else), or `chmod go-w` for your home folder (removing write permission for others). Pressing the run button beside the command does the same thing directly:

- it runs under your own account, asks for no password, and acts only on files you own;
- it **only takes access away** from others and can never open permissions up, no matter who triggers it;
- it opens the file without following symbolic links, so it cannot be tricked into changing a different file;
- afterward, the file is **checked again** rather than assumed fixed, and both **Home** and the report update from the result.

gAudit never suggests deleting a file, a backup, or a copy. It suggests closing off access instead, so fixing a problem never costs you something you cannot get back.

On a network folder, the server ultimately decides who can read what. The fix page notes this: changing permissions from your computer may not be enough, and whoever runs the server may need to help.
