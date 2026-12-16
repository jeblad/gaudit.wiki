## What Antivirus checks

The **Antivirus** check in gAudit looks at whether an antivirus program is there and doing its job: that **ClamAV** is installed, that its signatures are kept up to date, that something scans your files on a schedule, and what the last scan found. It reads how ClamAV is set up, as your user, and never scans by itself.

## The problem it addresses

An antivirus program recognizes harmful files it already knows, by their **signatures**: small descriptions of each known threat. New threats appear every day, so the signatures are updated several times a day. A program whose signatures are old does not know the newest threats, and one that never scans finds nothing, however up to date it is.

## What "OK" means

OK means that ClamAV is set up: its signatures are recent and kept up to date, and scans are made. It does not mean that the computer is free of harmful files. A scan that finds nothing means only that nothing it knows of was found. A harmful file too new for the signatures, or made to slip past them, is not seen.

An antivirus program is one layer among several. Keeping the system up to date, a firewall that turns away what you do not use, and care with what you download and run do more to keep harmful files out in the first place.

## How it works

**ClamAV** is the antivirus program the Linux distributions ship. **freshclam** keeps its signatures up to date. Files are scanned with **clamscan**, which loads the signatures each time, or with ClamAV's service (**clamd**), which keeps them in memory all the time and scans faster, at the cost of about 1 GB of memory. A program such as ClamTk or ClamUI lets you scan and set up scheduled scans without commands. gAudit can also set up a scan of your home folder of its own, on a schedule.

## What the report covers

- **ClamAV's service**: whether clamd starts with the computer.
- **Scanning**: the scans set up on a schedule, and when the last one ran.
- **Findings**: files the last scan found, each to look at before doing anything, since a file you made yourself can be a false alarm.
- **Virus signatures**: how old they are, and what keeps them up to date.
- **A program to scan with**: ClamTk or ClamUI, if one is installed.
- **User-mounted disks**: disks you plug in, scanned when you say so.
