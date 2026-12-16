Part of [[Backup]]. See also [[Secondary Copies|Backup-Secondary-Copies]].

## The problem

A copy of your backup at a cloud service guards against fire and theft: if the computer and everything in the house are lost, the copy at the service is not. But a copy that your account can reach is not safe from ransomware, a program that encrypts every file it can reach and asks for money to give them back. If it runs as you, it can spoil copies in a cloud service's folder on this computer, and the service's program then uploads the spoiled files too.

When the copies are *kept by root*, your account cannot reach them, here or at the service. Root is the administrator account on Linux. This page explains how that is set up, what the report shows, and how to get your files back.

## What you can do

### Set it up

Open the chevron on *Secondary Copies in the Cloud* in Backup's report, and press *Keep Them by Root*. Only the cloud's part changes; the disks stay as they are. The page walks you through these steps:

- **archivemount and rclone.** Root needs both. archivemount lets it read the copies without unpacking them, and rclone uploads them. The page offers to install what is missing.
- **A login for root at the service.** Root has a login of its own at the service, never yours. You make it in a terminal:

  ```
  sudo rclone config --config /etc/gaudit/rclone.conf
  ```

  rclone asks one thing at a time, and the page lists what to answer. With Jottacloud you first make a login token on its web site, which rclone trades for a lasting login. Keep the place rclone suggests, *Archive*: it is kept apart from what is synced to your computers, so the copies do not show up in your own cloud folder.

  Never choose *Set configuration password*. It locks rclone's file with a password, and root's upload runs by itself, with no one there to type it, so every upload would fail. The file is closed to everyone but root already.
- **The name of the place.** Type the name you gave in rclone, a colon, and a folder of its own, for example `jotta:gaudit-extstore`. gAudit refuses the top of the service: the folder must be one of its own, so gAudit can never remove anything else there.
- **How many, and how often.** One to four copies, written every week, about every two weeks or every month, only while the computer is on mains power.

Then *Set Up* asks for the administrator password, through the switch in the header bar.

**Turn on two-factor login at the service too.** Anyone who has your password for the service can empty it from a browser, and nothing on this computer can stop that. gAudit cannot see whether two-factor login is on, so check it in the service's own settings.

### What the report shows

Under *Secondary Copies in the Cloud* there is one row for each copy kept, as many as you chose, newest first. A row says when the copy was written, how much room it takes, and whether it is at the service yet, or that no copy is written there yet. A row about the upload shows only when it failed.

To write a copy now, press the run button at the right under the rows. It shows only when a new copy would differ from the last one, such as when you have changed the folders the copies take. A new backup is not seen there; the next copy by the timer takes it.

The parts of a copy are uploaded first, and its manifest last, so a copy at the service that has a manifest is whole.

- **The newest copy is overdue** when it is more than twice as old as how often you chose, and one day more. A copy is written only on mains power, so a laptop that is always on battery gets none.
- **The upload failed** most often because root's login at the service has run out, or because the name of the place is not the one in rclone. To see what rclone said:

  ```
  journalctl -u gaudit-xs-upload
  ```

  To make the login again, run the `rclone config` command above once more.

### Get files back

The copies are the same as on a stick: parts encrypted with age, and a manifest. You need only the age key that gAudit showed you when the copies were set up. You do not need the backup program's passphrase.

**From this computer.** The copies are kept in one file, `/var/backups/gaudit/copies.tar`. Mount it for reading only, then copy the copy you want out of it:

```
sudo mkdir -p /mnt/kept
sudo archivemount -o readonly /var/backups/gaudit/copies.tar /mnt/kept
sudo ls /mnt/kept
```

Each folder is one copy, named after the backup it was made from. A file called `.padding` is only filler; skip it. Copy the folder you want to your home folder, make it yours, and unmount:

```
sudo cp -r /mnt/kept/NAME ~/restore-copy
sudo chown -R "$USER": ~/restore-copy
sudo umount /mnt/kept
```

Put the folder's name in place of `NAME`.

**From the service.** If the computer is lost, download the copy's folder from the service, from its web page or with rclone on any computer.

Either way, go on from [See what a copy holds, and get files back](Backup-Secondary-Copies#see-what-a-copy-holds-and-get-files-back) in the folder you got.

### Switch it off

The setup page has *Switch Off*. It stops new copies and takes away what gAudit set up for root. The copies already kept here and at the service stay. Delete them yourself if you want the room back: the folder `/var/backups/gaudit` with `sudo`, and the folder at the service from its web page.

## Why it works this way

**Only root can reach the copies.** The folder `/var/backups/gaudit` is root's, and closed to every other account. Anyone can see that it is there, but not what is in it. The copies are written by a small program that runs as root, and uploaded by another, started by the system, never by your account. So a program on your account can neither read the copies nor change or delete them.

**Root has its own login at the service.** If root borrowed your login, a program on your account could use it to delete the copies at the service. With a login only root can read, it cannot. That is also why the copies go to a place of their own at the service, outside what is synced to your cloud folder.

**gAudit copies, never mirrors.** The upload adds the new copy to the service and removes only a copy it put there itself, once it is gone from this computer. If the file on this computer were lost, a mirror would empty the service too; a copy does not. A copy that was rotated out before it was ever uploaded in full stays at the service, since gAudit no longer knows it as its own; delete it from the service's web page.

**What it cannot stop:**

- A program that has taken over root's rights can delete the copies here and, with root's login, at the service. Only protection at the service itself holds against that, such as storage that cannot be changed for a while.
- Someone who has your password for the service can empty it from a browser. Two-factor login is the guard against that.
- A program that has gone bad on your account can still spoil a *new* copy, since the copy is made from your backup. It cannot touch the copies already kept.

**Room costs twice.** The copies take room both here and at the service, and the room at the service is room you pay for. While a new copy is written, there is one more here for a while. The setup page shows how much room there is before anything is set up.
