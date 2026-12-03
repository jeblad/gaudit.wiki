gAudit checks the security state of a Linux computer for people without special technical skills, and for those who look after a few computers for their family or friends. It reads how the computer is set up and tells you what it found. It does not take over the work of other tools: it checks that the basics are in place and running, and points you to the right tool, or the right command, for the rest.

The aim is that you can see at a glance whether something needs doing, understand why, and know what to do about it.

**If you look after the computers at home**, for your family or anyone else, that is real work, and often done by whoever in the house knows most about computers, at any age. This wiki is written with you in mind: each page says not only what gAudit found, but why it matters and how such things are usually done, so what you learn here is useful beyond gAudit. If something is unclear, you are probably not the only one; fix the page, or ask.

**About the language.** gAudit and this wiki use plain words on purpose, so that most people can follow them. If you work with computers for a living, some of it may read as simplified; that is a choice, not a mistake. Plain does not mean vague, though: each term is used for one thing only, and a word that has a precise meaning in the field is used with that meaning.

## Where to start

Open gAudit and look at the shield at the top. It tells you at a glance whether the checks found something. Under it, each check has a group with one row for each thing it looked at, and the warnings are the place to start. Press the arrow beside a group's title to open that check's full report. A row with a warning leads to a page that says what is wrong, what you can do about it, and why. Many of those pages end in *Read more*, which brings you to the page here that covers that kind of problem.

**Expect findings, even if you look after the computer well.** Checking every corner automatically turns up the dust every system collects over the years: packages left from an older release, a folder that got a second name when the language was changed, a service that came switched on with something you installed. Even a fresh installation can give warnings, since a distribution's defaults are not always the good practice gAudit checks against. A finding is not a mark against you or the one who set the computer up. It is a place to look.

Some choices differ from the good practice for a reason gAudit cannot know, such as installing updates by hand. For those it gives a *recommendation* instead of a warning, and keeping your choice is fine. Other findings are warnings whatever the reason, such as a shared folder that anyone on the network can change. What decides is who can reach what, not how the computer is used.

## What the symbols mean

Each row has a symbol in front of it:

- **Warning**: something is wrong, and the row leads to a page that explains it;
- **Recommendation** (an information mark): something that may be as it is for a good reason. It never makes the shield worse;
- **Check mark**: fine, and shown so that you can see what is in order too;
- **Question mark** (unknown): gAudit tried and could not find out;
- **Not supported on this system yet**: gAudit cannot check this on your system, which is different from *unknown*, where it tried and could not find out.

**A shield with a check mark means "no signs found", not "the computer is clean".** gAudit checks what it knows to check, the way it knows. Something it does not look for, or something hidden well enough, stays out of sight. Keep doing the usual things: install updates, use good passwords, be careful with what you download.

## How much is checked

The **report level**, a choice in the bar at the top of the window, decides how much is checked when gAudit opens and when you pick a level. *Quick* is the default, and as a rule it reads only what any user can read. The higher levels add more, and some checks then need **administrator rights**, which is the right to read and change the parts of the system that belong to everyone, not just to you. Such a check waits until you press the switch in the bar at the top. That switch is the only place gAudit asks for your password.

## Why gAudit does what it does

See [[Principles]] for the rules behind gAudit's choices: why it never installs a package it cannot check, why some things are recommendations and not warnings, why only the switch asks for your password, and more.

## The checks

- [[This Computer|This-Computer]]: what gAudit says about itself and the computer it runs on
- [[Updates]]: whether the computer gets updates, and where they come from
  - [[Packages Without a Source|Updates-Packages-Without-a-Source]]
  - [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]], such as Zoom and Discord
  - [[Software Sources|Updates-Software-Sources]]
- [[Private Files|Private-Files]]: whether others can read your passwords, keys and the like
- [[Firewall]]: whether incoming traffic meets a firewall
- [[Cloud Services|Cloud-Services]]: programs that keep a copy of your files with a cloud service, and who can read them there
- [[Flatpak]] and [[Snap]]: what apps may reach, and whether they are kept up to date
- [[AppImage]]: programs in a single file, and how old each is

Problems that several checks share have pages of their own, reached from each check: [[Automatic Updates|Automatic-Updates]], [[What a Sandbox Lets Through|What-a-Sandbox-Lets-Through]], [[Software That Lost Its Source of Updates|Software-That-Lost-Its-Source-of-Updates]], [[Left Behind|Left-Behind]], [[Software That Is Missing|Software-That-Is-Missing]] and [[A Secret Where Others Can Fetch It|A-Secret-Where-Others-Can-Fetch-It]].

## Something looks wrong?

Before opening an issue, look at the page for the check in question. Each one explains how its rules apply to common cases, and many results that look like mistakes are deliberate. gAudit never installs Discord for you, for one, because Discord does not sign its package.

If it still looks wrong, please [open an issue](https://github.com/jeblad/gaudit/issues) and include:

- which check and which row;
- what gAudit says, and what you expected;
- your distribution and its version (the *This computer* row on the app's Home page shows it);
- for a package, the output of `dpkg -s <package> | grep -E '^(Version|Maintainer)'` (on Debian and Ubuntu).

Please leave out anything private, such as file names in your home folder.
