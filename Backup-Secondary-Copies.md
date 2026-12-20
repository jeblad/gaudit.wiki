Part of [[Backup]].

## The problem

A secondary copy is an extra copy of your backup, written to USB sticks or disks that take turns, to a cloud service's folder on this computer, or to both. It is your last line of defense if everything else goes wrong: if the computer and its backup are lost together, the stick in the drawer or the copy at the cloud service still holds your files.

Most of this page is about the sticks; the copies in a cloud folder have a section of their own, [below](#copies-in-a-cloud-folder). gAudit keeps the sticks from being opened on the computer that writes them. That is what protects them: nothing running on your account can change the copies, not even a program that has gone bad. The other side of it is that when you plug the stick into this computer, it does not show up in Files. This page explains how to see what is on it and how to get your files back.

## What you can do

### What you need

- **The age private key.** It is the line that starts with `AGE-SECRET-KEY-1`, which gAudit showed you once when the copies were set up. Without it, nobody can read the copies, gAudit included. There is no way to recover it.
- **The programs age, zstd and tar.** On Debian and Ubuntu: `sudo apt install age zstd` (tar is always there).

You do **not** need the passphrase of the backup program (Borg). The copies are opened with the age key alone.

### A copy now

A stick gets a copy when it is plugged in and you say yes in the notification. When something has changed that the stick whose turn it is would get a new copy for, such as the folders the copies take, a run button shows at the right under the sticks in the report. It can be pressed when that stick is plugged in, and writes the copy at once; its tooltip says which stick to plug in.

### Open the stick

Choose one of these. None of them changes the copies.

**On another computer.** The stick is protected only on the computer that writes to it. On any other Linux computer it opens like any other stick, in Files.

**On this computer, for reading only.** This leaves the protection in place. You need the stick's ID, which the report shows on the stick's row under *Secondary Copies on External Disks* ("ID 1234-ABCD"). Put it in place of `1234-ABCD` below:

```
sudo mkdir -p /mnt/copies
sudo mount -o ro,umask=022 /dev/disk/by-uuid/1234-ABCD /mnt/copies
```

`-o ro` mounts it for reading only, so nothing can change what is on it while it is open. `umask=022` lets you read the files without `sudo`; most sticks are formatted as FAT, which keeps no owner of its own. On an ext4 stick, leave `,umask=022` out. When you are done:

```
sudo umount /mnt/copies
```

While it is mounted this way, gAudit writes no copy to it. It refuses a stick that is open somewhere else.

**For good.** If you want to use the stick for something else, take it out of the rotation in the report: select its row under *Secondary Copies on External Disks* and press the bin. You are asked whether to keep the copies on it or delete them too; deleting needs the stick plugged in. Either way it asks for the administrator password. After that it is an ordinary stick again, with the copies on it, or without them if you chose to delete them. Deleted copies cannot be brought back. Switching the secondary copies off does the same for every stick.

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

Nothing is written over: the files land in `~/restored`, and you move back what you need. When you are done, delete the [[key file|Glossary#key-file]]:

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

### Copies in a cloud folder

There are two ways to the cloud. Kept by root, the recommended one, has a page of its own: [[Kept by Root|Backup-Secondary-Copies-Kept-by-Root]]. This section is about the other way. The copies can also go to the folder a cloud service keeps on this computer, such as one set up with Jottacloud's or Dropbox's own program, or with rclone. gAudit writes them into a folder of its own there, `gaudit-extstore`, the same parts and manifest as on a stick, and the service's program uploads them. gAudit itself needs no network for it.

A copy is written by itself, once a week, about every two weeks or once a month, as you chose, and only while the computer is on mains power. A day on battery is made up the next day. Changes you make to the pool or to the folders the copies take wait for the next run. While something waits, a run button shows at the right under the rows (*Write a Copy Now*): it runs at once and brings the pool up to date. A place you added is filled with the newest backup, a place you marked goes, and a copy with the folders you chose now is written. A notification says when it is done.

**The copies are a pool that rotates.** You choose how many are kept, from one to four, and each place in the pool has a row in the report, under *Secondary Copies in the Cloud*. A row is named after the service and its number, *Jottacloud #1*, *Jottacloud #2*; click it to give it a name of your own. A new copy goes to a place with no copy, otherwise to the one with the oldest copy. The plus sign under the rows adds a place. The bin takes the selected place out of the pool. If it holds a copy, you are asked: *Delete Now* deletes the copy from the cloud folder, and the service deletes it at its end too, which frees the room you pay for; *Keep It Until Then* leaves it there, the row says *marked for removal*, and the place goes, with its copy, when the next copy has been written. Until then, *Keep It* takes the mark back. A place with no copy goes at once. *The copy before*, and the copy of a marked place, can be selected and deleted the same way, one at a time. A deleted copy cannot be brought back, and gAudit never deletes one on its own. On the last place, the bin stops the copies to the cloud folder altogether, after asking: the copies already there stay, so delete them one by one first if you want the room back. While no disk takes the copies, that is not offered, since the secondary copies would then stop altogether.

**What gAudit can see.** It sees the folder on this computer, not the service. It does not see whether everything in the folder has been uploaded yet, nor whether the room you pay the service for is running out: when the service is full, the upload stops while the copy on this computer looks fine. Check that in the service's own program now and then.

When the folder is mounted from the service, as with rclone, gAudit does not list it, since that would fetch it over the network. It writes down what is in the folder each time it has written a copy there, and the report shows that. Until the first copy is written, the report says the copies are not known.

**Getting files back.** Download the copy's folder from `gaudit-extstore` at the service, or copy it from the cloud folder on any computer where the service's program is set up. Then follow [See what a copy holds, and get files back](#see-what-a-copy-holds-and-get-files-back) above, in that folder. You need only the age key, as for a stick.

## Why it works this way

**A program on your account can change anything your account can open.** That is how ransomware works: it encrypts every file it can reach and asks for money to give them back. If the stick were opened for your account, it could encrypt the copies too, while the stick is plugged in. So the stick is never opened for your account. A small program that runs as the administrator writes the copies, and the system refuses everyone else who asks to open the stick. A program that has gone bad on your account cannot touch the copies already there.

**The copies are encrypted with a key the computer does not keep.** The computer holds only the public half, which can lock but not unlock. Whoever finds the stick cannot read it, and neither can a program on the computer. That is why the private key must be kept somewhere else, and why losing it loses the copies.

**What it cannot stop:**

- A program that has gone bad on your account can still spoil a *new* copy, since the copy is made from your backup. It cannot change the copies already on the stick. And gAudit removes an old copy only to make room for a new one, never the last whole one.
- A program that has taken over the administrator's rights can get around anything on the same computer. What holds against that is a stick that is not plugged in. That is why there are two or more sticks that take turns: the one in the drawer cannot be reached.

**A cloud folder guards against fire and theft, not against ransomware.** The folder is your account's to change, and what is changed there is uploaded too, so a program that has gone bad on your account can spoil the copies in it. That is why sticks that take turns are the better guard, and why you can use both: the sticks against ransomware, the cloud folder against losing the house.

**Room at a service costs.** Each copy is the whole backup, so three copies of 500 GB take 1.5 TB at the service. With one copy kept, the old one stays until the new one is whole, so the service holds two of them from the second copy on; the report shows the old one as *the copy before*, and the room shown when you set it up counts both. With more than one kept, the oldest goes when a new copy is begun, so the service never holds more than you chose.
