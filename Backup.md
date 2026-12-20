## What Backup checks

The **Backup** check in gAudit looks at the backups set up on your computer: where each one goes, when it last succeeded, how its newest run ended, and whether something runs it on a schedule. It reads the backup programs' own settings and records, as your user, and never reads the backups themselves.

## The problem it addresses

A disk can fail, a computer can be stolen, and a file can be deleted or overwritten by mistake. A **backup** is a copy of your files somewhere else, made again and again, so what is lost here can be brought back. It helps only if it is made regularly, goes to another disk than the files themselves, and is still being made today. Many backups stop without anyone noticing: a program set to run on a schedule that never starts, a disk that is no longer [[plugged in|Glossary#plugged-in]], a run that fails night after night.

## How backups are made

The program you see is the **front end**: **Pika Backup**, **Vorta** or **Déjà Dup**. It lets you choose what to back up, where, and how often. The copies themselves are made by the **backup solution** underneath it: **Borg** for Pika Backup and Vorta, **restic** or **duplicity** for Déjà Dup. gAudit can also set up a minimal backup of its own, with Borg, for those who want no front end.

gAudit sees only backups set up with Pika Backup, Déjà Dup, Vorta or gAudit itself. A backup made another way, by a script of your own or another program, is not seen, and the report does not count it.

A backup that is up to date says nothing of whether it can be brought back. Try restoring a file now and then, in the program that made the backup.

## What the report covers

- **Backups**: each backup that is set up, how it is made, where it goes and when it last succeeded.
- **Secondary copies**: an extra copy kept elsewhere, on disks that take turns or in a cloud service's folder; see [[Secondary Copies|Backup-Secondary-Copies]], and for copies at a cloud service that your account cannot reach, [[Kept by Root|Backup-Secondary-Copies-Kept-by-Root]].
- **Waiting for mains power**: backups that also run on battery.
- **Cloud folders in backups**: cloud folders a backup takes in, which it then fetches over the network each time.
- **Mounted in your home folder**: other disks and network folders mounted inside your home folder, which a backup may or may not take in.
