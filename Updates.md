The Updates check tells you whether this computer gets updates, and whether everything installed comes from somewhere that keeps it up to date.

Most security problems that hit ordinary computers are ones that were fixed long ago, on computers that never got the fix. Keeping updates flowing is the single most useful thing you can do, and the usual way to do it is to let the computer look for and install them by itself, every day.

## What is checked

On Linux, programs are installed and updated by the **package manager**: the part of the system that fetches **packages** (a program and its files, ready to install) from **software sources** (see [[Software Sources|Updates-Software-Sources]]) and keeps track of what is installed. On Debian and Ubuntu it is apt; you may know it from `sudo apt upgrade`. Two **daily jobs** run it in the background: one looks for updates, the other installs them, as set up.

gAudit reads how all this is set up: the package manager's settings, the daily jobs, when they last ran, and what is waiting to be installed. It never asks an updates app (such as Software Updater) what it thinks, because those apps come and go and can be set one way while the system does another. What counts is what the system actually does.

On Debian and Ubuntu everything below is checked. Fedora and Arch are checked as far as their package systems allow; a check that cannot be done there says *Not supported on this system yet*, which is different from *unknown* (gAudit tried and could not find out). Arch has no automatic updates by design, so that row always says it is not supported.

## On Home and in the report

**Home** shows one row per problem, each a summary ("2 security updates are waiting"), or one row saying nothing needs attention. Recommendations never show on Home.

**The report** shows everything, grouped by the questions you would ask. Opening it from Home shows the *simplified report* Home made. The thorough level adds the check of package files, which needs administrator rights.

## The report

### Status now

- **Security updates waiting** is always a warning: until they are installed, the problems they fix stay open on this computer. The row also says when updates were last looked for.
- **Other updates waiting** is a warning when nothing installs them automatically and no package has been installed or updated for more than two weeks. Otherwise it is information: updates come all the time, and a few waiting a day or two is normal.
- **When updates were last looked for** gets a row of its own only when it is more than seven days ago, or cannot be found out.

*What you can do:* install the updates from the row's fix page, or with your system's updates app. If it keeps happening, check *Keeps itself up to date* below.

### Keeps itself up to date

- **Looking for updates** set to *never* is a warning: the computer then never even learns that a security update exists.
- **The daily jobs** being switched off is a warning: the settings then have no effect.
- **Installing updates automatically** switched off is a **recommendation**, not a warning. There can be good reasons to install updates yourself, for one on a computer where an update must not interrupt work. If so, leave it; gAudit will not keep asking.

*What you can do:* on Ubuntu, open *Software & Updates*, the *Updates* tab, and choose to look for updates daily and install security updates automatically. That is what most households want. The fix pages can also do it for you (see below).

### Where updates come from

- **The source of security updates** should be the distribution itself. A country mirror may lag behind, so a mirror is a warning.
- **Software sources** that are set up but never read, or switched off at a release upgrade: see [[Software Sources|Updates-Software-Sources]].
- **Packages without a source**, which get no updates: see [[Packages Without a Source|Updates-Packages-Without-a-Source]].
- **Other package systems** with packages installed (for example rpm on a Debian system) are a warning: gAudit cannot see what they installed, so none of it is checked.

### Programs you update yourself

Programs installed from a downloaded package, such as Zoom or Discord: see [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]].

### Package files

At the thorough level, every file a package installed is compared with the checksum it came with. A **checksum** is a short fingerprint of a file's contents: if one byte changes, it no longer matches. A file that was changed or is gone is a warning. It may be harmless, such as a program changing its own file, but nothing should change installed files. Your own settings in `/etc` are not counted.

*What you can do:* if you did not change the files yourself, reinstall the packages from the fix page. That puts their own files back and keeps your settings.

## Fixing what it finds

Every row with a problem leads to its own page with the fix for exactly that problem.

**Commands are shown exactly as they run.** A fix page shows the command in a field you can copy, and below it, what each part does in plain words. For example, that `-y` answers yes on your behalf, and that a settings file you changed is kept. So whether you press the run button or copy the command into a terminal, you know what will happen, and you can look the command up to learn more. On Debian and Ubuntu the run button runs that very command. It needs administrator rights, so it waits until you use the switch beside the title.

**A run button goes grey once its run is over**, whatever came of it, since such a command is usually meant to be done once. Open the page again to run it again.

**What a system tool changes cannot be undone from gAudit.** A package manager runs its packages' own scripts, and not all of what they do can be known beforehand. Only gAudit's own setting can be undone:

**Installing updates automatically.** When no updates app is installed, the fix page can switch automatic installation on by writing a small settings file of gAudit's own, and **Undo** removes it again. When an updates app (Software Updater, Synaptic, GNOME Software and others) is installed, gAudit leaves the setting to that app, since a file of gAudit's would override what the app shows, and you would no longer see in the app what actually happens.
