Private Files checks whether anyone but you can read your passwords, keys and similar files.

On Linux, every file and folder has **permissions**: who may read it, change it, or open it (for a folder). They are set separately for the owner (usually you), for a **group** of accounts, and for every other account on the computer. A file with the wrong permissions can be read by every account, also those used by programs and services running on the computer, without anyone noticing.

*The aim:* that what only you should read, only you can read, and that fixing it takes one click and never costs you a file.

## What it looks for

- **Keys and credentials**: SSH and GnuPG keys (used to log in to other computers and to sign or encrypt), and the credential files of common tools (`.netrc`, `.pgpass`, `.git-credentials`, `.my.cnf`, AWS, Kubernetes, Docker, GitHub's `gh`, rclone and others);
- **Password stores and keyrings**: pass, KWallet, GNOME Keyring, the NSS database, GNOME Remote Desktop's key;
- **Browsers' and mail programs' password files**: Firefox, Thunderbird and Chromium-based browsers, also when installed as a Flatpak or snap;
- **Private keys anywhere** (in the full search): a file is recognised by what a key looks like inside it, not by a mention of one.

gAudit reports where a file is, its permissions and who can reach it. It **never reads out or shows the contents**.

## What "can be reached" means

gAudit asks: can anyone but you read the file, through the folders on the way to it? So a file that is readable on its own, inside a folder only you can open, is fine.

Your **own private group** counts as you. Many systems give each user a group of their own with no other members, and make new files readable to it (Ubuntu does). Such a file is not reachable by anyone else.

A file others can reach is a **warning**, sorted by who: other groups, or every account on the computer. Files only you can read are normal and not listed as problems.

Two folders follow stricter rules, the ones their own tools insist on. **`~/.ssh`** and **`~/.gnupg`** must have exactly the permissions SSH and GnuPG require, otherwise those tools refuse or warn. Your **home folder** must not be writable by others: anyone who can write there can change what your programs read when they start.

## On Home and in the full search

**Home** (the quick level) checks the usual places only. That is fast, and the report says so.

**The full search**, from the plugin's own page, also searches your whole home folder, and any folders you add:

- **folders on another disk or on the network**. The places your file manager knows (bookmarks, mounted disks) are added for you, and you can take any of them off the list;
- **caches and program code** (`.git`, `node_modules` and the like) are left out, since they are rebuilt anyway. *Search Caches Too* includes the caches. The report always says how many cache folders were not searched;
- **Read Files Up To** sets how large a file may be for its start to be read when looking for a key. Larger files are judged by name only;
- **long searches** show how far they have come and where they are, and ask after ten minutes whether to keep going. A search that stopped early says so, and names the folders that were large or slow.

Findings on a **network folder** are marked uncertain: the permissions you see there may not be the ones the server applies.

*What you can do:* run the full search now and then, and after copying files from another computer or a backup. Old copies of a home folder are a common place for keys others can read.

## Fixing it

Each finding others can reach leads to its own page, **Make It Private**, with the command that fixes it to copy: `chmod go-rwx` on the file (take reading, writing and opening away from the group and others), or `chmod go-w` on your home folder (take writing away from them). The run button does the same thing directly:

- it runs as you, with no password, and only on files you own;
- it **only ever takes access away** from others. It can never open anything up, whoever asks;
- it opens the file without following any link, so it cannot be tricked into changing another file;
- afterwards the file is **checked again**, never assumed fixed, and Home and the report follow.

gAudit never suggests deleting a file, a backup or a copy. It suggests closing the access to it instead, so a fix never costs you something you cannot get back.

On a network folder, the server decides who can read what. The fix page says so: changing the permissions from your computer may not be enough, and whoever runs the server may need to help.
