Part of Backup.

## The problem

A secondary copy is an extra copy of your backup, written to USB sticks or disks that take turns. It is your last line of defense if everything else goes wrong: if the computer and its backup are lost together, the stick in the drawer still holds your files.

gAudit keeps these sticks from being opened on the computer that writes them. That is what protects them: nothing running on your account can change the copies, not even a program that has gone bad. The other side of it is that when you plug the stick into this computer, it does not show up in Files. This page explains how to see what is on it and how to get your files back.

## What you can do

### What you need

- **The age private key.** It is the line that starts with `AGE-SECRET-KEY-1`, which gAudit showed you once when the copies were set up. Without it, nobody can read the copies, gAudit included. There is no way to recover it.
- **The programs age, zstd and tar.** On Debian and Ubuntu: `sudo apt install age zstd` (tar is always there).

You do **not** need the passphrase of the backup program (Borg). The copies are opened with the age key alone.

### Open the stick

Choose one of these. None of them changes the copies.

**On another computer.** The stick is protected only on the computer that writes to it. On any other Linux computer it opens like any other stick, in Files.

**On this computer, for reading only.** This leaves the protection in place. You need the stick's ID, which the report shows on the stick's row under *Secondary Copies* ("ID 1234-ABCD"). Put it in place of `1234-ABCD` below:

```
sudo mkdir -p /mnt/copies
sudo mount -o ro,umask=022 /dev/disk/by-uuid/1234-ABCD /mnt/copies
```

`-o ro` mounts it for reading only, so nothing can change what is on it while it is open. `umask=022` lets you read the files without `sudo`; most sticks are formatted as FAT, which keeps no owner of its own. On an ext4 stick, leave `,umask=022` out. When you are done:

```
sudo umount /mnt/copies
```

While it is mounted this way, gAudit writes no copy to it. It refuses a stick that is open somewhere else.

**For good.** If you want to use the stick for something else, take it out of the rotation in the report: select its row under *Secondary Copies* and press the bin. This asks for the administrator password. After that it is an ordinary stick again, and the copies already on it stay there. Switching the secondary copies off does the same for every stick.

### Find the copy you want

The copies are in the folder `gaudit-extstore` on the stick, one folder for each. A folder is named after the backup it was made from (with `+` and eight more letters at the end when the same backup was copied again with other folders chosen), and holds the copy in parts (`part-0000.zst.age`, `part-0001.zst.age`, …) and a file called `manifest`. A folder without a manifest is a copy that was never finished; skip it.

The line `made` in the manifest says when the backup was made, in seconds since 1970. This shows it as a date:

```
date -d @$(awk '/^made /{print $2}' manifest)
```

### See what a copy holds, and get files back

Put the age private key, the `AGE-SECRET-KEY-1` line you kept when the copies were set up, in a file only you can read:

```
umask 077
nano ~/key.txt                     # paste the AGE-SECRET-KEY-1 line, save
```

Then run these in the copy's folder. To list what the copy holds, without unpacking anything:

```
for p in part-*.zst.age; do age -d -i ~/key.txt "$p" || exit 1; done | zstd -d | tar -t
```

Each part is encrypted on its own, so each is decrypted in turn and the results are joined into one archive.

To unpack all of it into a folder of its own:

```
mkdir -p ~/restored
for p in part-*.zst.age; do age -d -i ~/key.txt "$p" || exit 1; done | zstd -d | tar -x -C ~/restored
```

To unpack only one folder, name it at the end, the way the list above shows it: without the first `/`, for example `home/you/Documents`:

```
for p in part-*.zst.age; do age -d -i ~/key.txt "$p" || exit 1; done | zstd -d | tar -x -C ~/restored home/you/Documents
```

Nothing is written over: the files land in `~/restored`, and you move back what you need. When you are done, delete the key file:

```
rm ~/key.txt
```

### Check a copy without the key

The manifest lists each part with its checksum. This checks the parts on the stick against it, without the key:

```
awk '/^part /{print $6"  "$2}' manifest | sha256sum -c
```

Every line should end in `OK`. A part that fails has changed since it was written, or the stick is wearing out. Use another copy, and do not rely on that stick.

The same instructions are in the file `README.md` at the top of the stick, so they are there even without this page.

## Why it works this way

**A program on your account can change anything your account can open.** That is how ransomware works: it encrypts every file it can reach and asks for money to give them back. If the stick were opened for your account, it could encrypt the copies too, while the stick is plugged in. So the stick is never opened for your account. A small program that runs as the administrator writes the copies, and the system refuses everyone else who asks to open the stick. A program that has gone bad on your account cannot touch the copies already there.

**The copies are encrypted with a key the computer does not keep.** The computer holds only the public half, which can lock but not unlock. Whoever finds the stick cannot read it, and neither can a program on the computer. That is why the private key must be kept somewhere else, and why losing it loses the copies.

**What it cannot stop:**

- A program that has gone bad on your account can still spoil a *new* copy, since the copy is made from your backup. It cannot change the copies already on the stick. And gAudit removes an old copy only to make room for a new one, never the last whole one.
- A program that has taken over the administrator's rights can get around anything on the same computer. What holds against that is a stick that is not plugged in. That is why there are two or more sticks that take turns: the one in the drawer cannot be reached.
