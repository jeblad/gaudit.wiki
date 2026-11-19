gAudit checks the security state of a Linux computer for people without special technical skills, and for those who look after a few computers for their family or friends. It reads how the computer is set up and tells you what it found. It does not take over the work of other tools: it checks that the basics are in place and running, and points you to the right tool, or the right command, for the rest.

The aim is that you can see at a glance whether something needs doing, understand why, and know what to do about it.

**If you look after the computers at home**, for your family or anyone else, that is real work, and often done by whoever in the house knows most about computers, at any age. This wiki is written with you in mind: each page says not only what gAudit found, but why it matters and how such things are usually done, so what you learn here is useful beyond gAudit. If something is unclear, you are probably not the only one; fix the page, or ask.

**About the language.** gAudit and this wiki use plain words on purpose, so that most people can follow them. If you work with computers for a living, some of it may read as simplified; that is a choice, not a mistake. Plain does not mean vague, though: each term is used for one thing only, and a word that has a precise meaning in the field is used with that meaning.

*This wiki describes gAudit 0.1.x. Anyone can edit it: if something here is hard to follow, please rewrite it.*

## Reading the results

**Expect findings, even if you look after the computer well.** Checking every corner automatically turns up the dust every system collects over the years: packages left from an older release, a folder that got a second name when the language was changed, a service that came switched on with something you installed. Even a fresh installation can give warnings, since a distribution's defaults are not always the good practice gAudit checks against. A finding is not a mark against you or the one who set the computer up; it is a place to look, with an explanation of what it is and what can be done. And where you have chosen something on purpose that differs from the good practice, such as installing updates by hand or sharing a folder, gAudit cannot know your reasons: it then gives a *recommendation* rather than a warning, and keeping your choice is fine.

**Home** gives you the overall picture: a shield at the top, and below it one group per check (Updates, Private Files, Firewall and so on). Each group shows only what needs attention, summed up ("2 security updates are waiting"), or a single row saying nothing does. The arrow beside a group's title opens that check's full report. Home is kept short on purpose, so that what it shows is worth acting on.

**A report** lists everything the check looked at, each row with a symbol:

- **Warning**: something is wrong. The row leads to a page that explains it and shows how to fix it;
- **Recommendation** (an information mark): something that may be off for a good reason, such as installing updates yourself. gAudit mentions it in the report and leaves it there; it never shows on Home;
- **Check mark**: fine;
- **Question mark**: gAudit tried and could not find out;
- **Not supported on this system yet**: gAudit cannot check this on your system. That is not the same as *unknown*.

**A green shield means "no signs found", not "the computer is clean".** gAudit checks what it knows to check, the way it knows. Something it does not look for, or something hidden well enough, stays out of sight. Keep doing the usual things: install updates, use good passwords, be careful with what you download.

**The report level**, the choice right below *This computer* on Home, decides how much is checked when gAudit opens. *Quick* reads only what any user can read. Higher levels add checks that need **administrator rights**: the right to read and change the parts of the system that belong to everyone, not just to you. Such a check waits until you use the switch beside the title, which asks for your password.

## Why gAudit does what it does

See [[Principles]] for the rules behind gAudit's choices: why it never installs a package it cannot check, why some things are recommendations and not warnings, why only the switch asks for your password, and more.

## The checks

- [[Updates]]: whether the computer gets updates, and where they come from
  - [[Packages Without a Source|Updates-Packages-Without-a-Source]]
  - [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]], such as Zoom and Discord
  - [[Software Sources|Updates-Software-Sources]]
- [[Private Files|Private-Files]]: whether others can read your passwords, keys and the like
- [[Firewall]]: whether incoming traffic meets a firewall
- [[Flatpak]] and [[Snap]]: apps that are no longer kept up to date

## Something looks wrong?

Before opening an issue, look at the page for the check in question. Each one explains how its rules apply to common cases, and many results that look like mistakes are deliberate. Discord is never installed, for one, because it does not sign its package.

If it still looks wrong, please [open an issue](https://github.com/jeblad/gaudit/issues) and include:

- which check and which row;
- what gAudit says, and what you expected;
- your distribution and its version (the *This computer* row on Home shows it);
- for a package, the output of `dpkg -s <package> | grep -E '^(Version|Maintainer)'` (on Debian and Ubuntu).

Please leave out anything private, such as file names in your home folder.
