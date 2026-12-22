gAudit checks the security state of a Linux computer for people without special technical skills, and for those who look after a few computers for family or friends. It reads how the computer is set up and tells you what it found. It does not take over the work of other tools: it checks that the basics are in place and running, and points you to the right tool, or the right command, for the rest.

The aim is that you can see what needs attention, understand why, and put things right without having to guess.

If you look after computers at home, for family or anyone else, that is real work, and it is often done by whoever in the household knows most about computers, at any age. This wiki is written with you in mind. Each page explains not only what gAudit found, but why it matters and how these things usually work, so what you learn here is useful beyond this program. If something is unclear, you are probably not the only one; fix the page, or ask.

gAudit and this wiki use plain words on purpose, so most people can follow along. If you work with computers for a living, some explanations may seem simplified; that is deliberate, not an oversight. Plain does not mean vague, though. Each term is used for one thing only, and a word with a precise technical meaning is used with that meaning.

## Where to start

Open gAudit and look at the shield at the top of the Home page. It tells you at a glance whether the checks found anything. Under it, each check has its own group summarizing what needs attention, and warnings are the place to start. Click the arrow beside a group's title to open that check's report. Inside the report, a row with a warning opens a page explaining what is wrong, what you can do about it, and why. Many of those pages end with "Read more", which brings you to the wiki page for that kind of problem.

Expect findings, even if you take good care of the computer. Checking every corner automatically turns up the dust every system collects over time: packages left over from an older release, a folder that got a second name when the system language changed, or a service switched on by something you installed. Even a fresh installation can have warnings, because a distribution's defaults do not always match the good practices gAudit checks against. A finding is not a mark against you or whoever set up the computer; it is simply a place to look.

Some choices differ from those practices for a reason the program cannot know, such as installing updates by hand. For those, it gives a [[recommendation|Glossary#recommendation]] instead of a warning, and keeping your choice is fine. Other findings are warnings regardless of how the computer is used, such as a shared folder that anyone on the network can change. What decides is who can reach what, not how the computer is used.

## What the symbols mean

Each row has a symbol in front of it:

- **Warning**: something is wrong, and the row (in the report) opens a page that explains it;
- **Recommendation** (an information mark): something that may be intentional for a good reason. It never makes the overall shield worse;
- **Check mark**: fine, shown so you can see what is in order too;
- **Question mark** (unknown): gAudit tried to check, but could not find out;
- **Not supported on this system yet**: gAudit cannot run this check on your system yet, which is different from [[unknown|Glossary#unknown]], where it tried and could not find out.

A shield with a check mark means "no signs of problems found," not "the computer is clean." gAudit checks what it knows how to check, in the ways it knows. Anything it does not look for, or anything hidden well enough, stays out of sight. Keep following good habits: install updates, use strong passwords, and be careful with what you download.

## How much is checked

The [[report level|Glossary#report-level]], chosen from the menu in the header bar at the top of the window, decides how much is checked when gAudit opens and whenever you pick a new level. "Quick" is the default, and it generally reads only what any regular user can read. Higher levels check more, and some checks then need [[administrator rights|Glossary#administrator-rights]], the permission to read and change parts of the system that belong to everyone, not just your account. A check that needs those rights waits until you press the switch in the header bar. That switch is the only place gAudit asks for your password.

## Why gAudit works this way

The words gAudit uses, and what each one means, are in the [[Glossary]].

See [[Principles]] for the rules behind gAudit's choices: why it never installs a package it cannot verify, why some things are recommendations rather than warnings, why only the switch asks for your password, and more.

## The checks

- [[This Computer|This-Computer]]: what gAudit says about itself and the computer it runs on
- [[Private Files|Private-Files]]: whether others can read your passwords, keys, and similar files
- [[Updates]]: whether the computer gets updates, and where they come from
  - [[Packages Without a Source|Updates-Packages-Without-a-Source]]
  - [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]], such as Zoom and Discord
  - [[Software Sources|Updates-Software-Sources]]
- [[Flatpak]] and [[Snap]]: what apps can reach, and whether they are kept up to date
- [[AppImage]]: programs distributed as a single file, and how old each copy is
- [[Firewall]]: whether incoming traffic meets a firewall
- [[Antivirus]]: whether ClamAV is installed, keeps its virus signatures up to date, and scans on a schedule
- [[Backup]]: whether your files are backed up to another disk, and kept up to date
  - [[Secondary Copies|Backup-Secondary-Copies]] on external disks and in the cloud
  - [[Kept by Root|Backup-Secondary-Copies-Kept-by-Root]]
- [[Remote Access|Remote-Access]]: services that let another computer see, control, or log in to this computer, and your account's login keys
- [[Shared Folders|Shared-Folders]]: what this computer shares on the local network, which sharing services can start, and secrets in shared folders
- [[File Sharing|File-Sharing]]: peer-to-peer programs, internet tunnels, interactive file transfers, and secrets in what is shared
- [[Cloud Services|Cloud-Services]]: programs that sync your files with a cloud service, and who can read them there

Problems shared across several checks have their own pages, linked from each check: [[Automatic Updates|Automatic-Updates]], [[What a Sandbox Lets Through|What-a-Sandbox-Lets-Through]], [[Software That Lost Its Source of Updates|Software-That-Lost-Its-Source-of-Updates]], [[Left Behind|Left-Behind]], [[Software That Is Missing|Software-That-Is-Missing]], [[Who Published the App|Flatpak-Who-Published-the-App]], and [[A Secret Where Others Can Fetch It|A-Secret-Where-Others-Can-Fetch-It]].

## Something looks wrong?

Before opening an issue, check the page for that specific check. Each page explains how its rules apply to common situations, and many results that look like mistakes are intentional. For example, gAudit never installs Discord for you because Discord does not sign its package.

If it still looks wrong, please [open an issue](https://github.com/jeblad/gaudit/issues) and include:

- which check and which row;
- what the program says, and what you expected;
- your distribution and its version (shown in the "This computer" row on Home);
- for a package, the output of `dpkg -s <package> | grep -E '^(Version|Maintainer)'` (on Debian and Ubuntu).

Please leave out anything private, such as file names from your home folder.
