## The problem

A service that lets other computers in, such as desktop sharing or a media server, is often switched off without being locked. Off only means it is not running now. GNOME Settings can start it again, and so can any other program that asks for it, without you seeing it happen. Many people switch a service on once, for a reason they have forgotten, and it keeps being started long after. This page explains what gAudit means by a locked service, and how to lock or unlock one.

## What you can do

Lock a service until you have a clear need for it. The service's page in gAudit has a "Lock" button, with "Undo" at the far left:

- A service that belongs to your own session, such as GNOME's Remote Desktop, Media Sharing (Rygel) or GNOME Sharing, is locked as you, with no password. If it is running, it is stopped as well, since a lock that leaves it running locks nothing.
- A service that belongs to the whole computer, such as Remote Login, the NFS server, MiniDLNA, an FTP server or another file server, is locked through the administrator switch in the header bar, so it asks for the administrator password.

Unlocking takes the lock away again. It starts nothing by itself: the service is then as it was before, so Settings or another program may start it. You can also unlock it in a terminal, with the name the page shows:

```
systemctl --user unmask gnome-remote-desktop.service
sudo systemctl unmask nfs-server.service
```

The first is for a service of your own session, the second for one of the whole computer.

Keeping a service unlocked is fine when you use it. Lock it when you are done, and unlock it the next time you need it.

## How gAudit evaluates this

Locking a service is what systemd calls masking it: its unit is pointed at nothing, so it cannot be started by anything, not with the computer, not by Settings and not by another program. Nothing else is changed: no setting, no shared folder and no file.

- A service that is running or starts with the computer is a [[warning|Glossary#warning]], since others can reach it now.
- A service that is off but not locked is a [[recommendation|Glossary#recommendation]] to lock it.
- A locked service is [[ok|Glossary#ok]].
- A service the administrator locked for every account is ok too. You cannot unlock it from your own account, and the row says so.

A lock stops the service's unit, not its program. Anyone who starts the program by hand in a terminal can still run it. The lock is there to keep the service from being started without anyone noticing, not to stop someone who means to start it.
