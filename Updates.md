The **Updates** check in gAudit tells you whether your computer receives updates, and whether everything installed comes from somewhere that keeps it up to date.

Many attacks on ordinary computers use flaws that have already been fixed. Keeping updates flowing is the single most effective step you can take, and the easiest way is to let the computer check for and install them automatically every day.

## What is checked

On Linux, programs are installed and updated by the [[package manager|Glossary#package-manager]]: the system tool that fetches [[packages|Glossary#package]] (a program and its files, ready to install) from [[software sources|Glossary#software-source]] (see [[Software Sources|Updates-Software-Sources]]) and tracks what is installed. On Debian and Ubuntu, this is `apt`, which you may know from `sudo apt upgrade`. Two **daily jobs** run it in the background: one checks for updates, and the other installs them according to your settings.

gAudit reads how all of this is configured: the package manager's settings, the daily jobs, when they last ran, and which updates are waiting. It never relies on a graphical updates app (such as Software Updater) to tell it what is configured, because those apps come and go and their settings can be overridden elsewhere on the system. What matters is what the system actually does.

On Debian and Ubuntu, everything listed below is checked. Fedora and Arch are checked as far as their package systems allow; any check that cannot run there says *Not supported on this system yet*, which is different from *unknown* (where the program tried to check, but could not find out). Arch has no built-in automatic updates by design, so that row always says it is not supported.

## On Home and in the report

On gAudit's **Home** page, this check shows one summary row per problem (for example, "2 security updates are waiting"), or a single row saying nothing needs attention. **Recommendations** never appear on Home. They are suggestions for choices that may be intentional.

**The report** shows everything, grouped by the questions you would naturally ask, at the [[report level|Glossary#report-level]] you have chosen in the header bar. Choosing the *Thorough* level adds a check of installed package files, which requires [[administrator rights|Glossary#administrator-rights]] (and therefore your password).

## The report

### Status now

- **Security updates waiting** is always a **warning**: until they are installed, the flaws they fix remain open on your computer. The row also shows when updates were last checked for.
- **Other updates waiting** is a warning when nothing installs updates automatically and no package has been installed or updated for more than two weeks. Otherwise it is shown as information: updates arrive constantly, so a few waiting for a day or two is normal.
- **When updates were last checked for** gets its own row only when it was more than seven days ago, or could not be determined.

*What you can do:* install the waiting updates from the row's fix page, or using your system's updates app. If updates keep piling up, look at *Keeps itself up to date* below.

### Keeps itself up to date

- **Looking for updates** set to *never* is a warning: the computer never even learns that a security update exists.
- **The daily jobs** being switched off is a warning, because the update settings then have no effect.
- **Installing updates automatically** switched off is a **recommendation**, not a warning. There can be good reasons to install updates by hand. One example is a computer where an automatic update must not interrupt your work. If that is your choice, leave it as it is; gAudit will not keep nagging you.

*What you can do:* on Ubuntu, open *Software & Updates*, go to the *Updates* tab, and choose to check for updates daily and install security updates automatically. That is the right setup for most households. The fix pages can also configure this for you (see below).

### Where updates come from

- **The source of security updates** should be the distribution itself. A country [[mirror|Glossary#mirror]] may lag behind, so using a mirror raises a warning.
- **Software sources** that are configured but never read, or that were switched off during a release upgrade: see [[Software Sources|Updates-Software-Sources]].
- **Packages without a source**, which receive no updates: see [[Packages Without a Source|Updates-Packages-Without-a-Source]].
- **Other package systems** with installed packages (for example, `rpm` on a Debian system) raise a warning: gAudit cannot see what they installed, so none of those packages are checked.

### Programs you update yourself

Programs installed from a downloaded package, such as Zoom or Discord: see [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]].

### Package files

At the *Thorough* report level, every file installed by a package is compared with the [[checksum|Glossary#checksum]] it shipped with. A checksum is a short fingerprint of a file's contents; if even one byte changes, the checksum no longer matches. A file that has changed or gone missing raises a warning. It may be harmless, for example when a program modifies one of its own files. Installed system files should still generally stay untouched. Your own configuration files in `/etc` are excluded.

*What you can do:* if you did not change the files yourself, reinstall the affected packages from the fix page. That restores their original files while keeping your settings.

## Fixing what it finds

Every row that reports a problem opens a dedicated fix page for that issue.

**Commands are shown exactly as they run.** A fix page displays the command in a field you can copy, and explains in plain language underneath what each part does. For instance, `-y` answers yes on your behalf, and any settings file you edited is preserved. Whether you press the run button or copy the command into a terminal, you know what will happen, and you can look the command up to learn more. On Debian and Ubuntu, the run button runs that exact command. Because it needs administrator rights, it waits until you use the switch in the header bar.

**A run button turns gray once it finishes**, regardless of the outcome, since commands like these are usually meant to run once. Reopen the page if you need to run it again.

**Changes made by a system tool cannot be undone from gAudit.** A package manager runs each package's own install scripts, and not everything they do can be known ahead of time or reversed automatically. Only gAudit's own settings can be undone from inside the program:

- **Installing updates automatically.** When no graphical updates app is installed, the fix page can turn on automatic installation by writing a small settings file owned by gAudit, and **Undo** removes it again. When an updates app (such as Software Updater, Synaptic, or GNOME Software) is installed, gAudit leaves the setting to that app. Writing its own file would override what the app displays. The app would then no longer reflect what the system actually does.
