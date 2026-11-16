These are the rules behind the choices gAudit makes. When a result surprises you, the reason is usually here. Each rule says what gAudit does, why, and what it is meant to achieve.

## gAudit checks; it does not take over

gAudit reads how the computer is set up: settings, files, what is installed, what runs. It reads these directly, not through what other programs report, so a program that is set one way while the system does another cannot mislead it.

It changes something only when you ask for it, on a fix page, with a fixed operation that does exactly what the page shows. It never starts a change on its own. Work that needs deep knowledge of one tool, such as scanning single folders for viruses, belongs in that tool.

*The aim:* you stay in charge of your computer. gAudit tells you what it sees, and the decisions are yours.

## Warnings and recommendations

A **warning** means something is wrong: security updates waiting, a key others can read, no firewall in front of a service.

A **recommendation** is for something that may be off for a good reason: installing updates yourself, a program you update yourself, a source switched off at a release upgrade. gAudit tells you once, in the report, and leaves it. Recommendations never show on Home.

*The aim:* when gAudit warns, it matters. A tool that complains about everything soon gets ignored, also when it is right. If you have a recommendation you disagree with, leave it as it is; gAudit will not keep asking.

## No levels of danger

gAudit says **who can reach what**: that every account on the computer can read a file, or that nothing updates a package. It never says how likely an attack is. That would take knowledge of the computer, its users and the world around it that gAudit cannot have, and a guess dressed up as a number helps no one.

For the same reason, no warning is softened by how you use the computer ("only I use it"). What is reachable is reachable.

*The aim:* facts you can check and act on, not a score you have to trust. Whether a finding matters for *your* household is for you to judge, and the fix pages give you what you need to judge it.

## "Probably" means probably

Where the computer keeps no record, gAudit says *probably* and goes no further. The package manager (the part of the system that installs and updates programs) does not record where a package came from, for one, so "probably left over from an older release" is a rule of thumb, and gAudit says so.

When gAudit cannot find something out at all, it says *unknown*, never a guess.

*The aim:* you can trust what gAudit states as fact, and you know when to look closer yourself.

## Only the switch asks for your password

Some checks and fixes need **administrator rights**: the right to read and change the parts of the system that belong to everyone, which is why your password is asked for. gAudit never opens a password dialog by itself. A check that needs your password waits, and the switch beside the title gets a coloured disc behind it. Only when you press that switch are you asked for your password, and then everything that was waiting goes on.

While the dialog is open, gAudit changes nothing that could take the focus from it, so what you type always lands in the password field.

The rights last two minutes after the last thing that needed them, and never more than thirty minutes in all. The switch always shows whether gAudit has them, and you can drop them at once from it.

*The aim:* you learn to give your password only after pressing gAudit's own switch, never just because a dialog appeared. A password dialog that pops up out of nowhere is exactly what harmful software would show to get your password; this habit makes such a fake easier to spot, also outside gAudit.

## What you see is what runs

A fix page shows the command it runs exactly as it runs, options and all, and says in plain words what each part does. Pressing the run button and copying the command into a terminal do the same thing.

gAudit does not offer to run anything it cannot keep in hand: no chains of commands, no pipes, nothing through a shell. A fix that takes several commands is shown as steps, each on its own.

A run button goes grey once its run is over, whatever came of it. Such a command is usually meant to be run once, and running it twice could cause trouble.

*The aim:* informed consent. You know what will happen before it happens, and if you want to learn how it is done, the command is right there to read, copy and look up.

## gAudit never installs what it cannot check

Installing a package means running its maker's scripts with full administrator rights. Anyone can put a package on a website, so the way to know who made one is a **signature**: a mark made with the maker's secret **key**, which anyone can check against the maker's public key. gAudit installs a downloaded package only when:

- it is **signed**, with the maker's key that gAudit knows by its fingerprint (a short code that identifies one key);
- every part of it matches what the signature lists;
- it is the package and version that was asked for, and newer than the one installed.

An **unsigned** package is never installed, however popular the program (Discord is one). A signature that checks but is **weaker than expected** (Zoom's uses SHA-1) is your choice: gAudit shows what it checked and what is weaker, and offers *Install Anyway*. See [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]].

When gAudit lists a maker's key, it vouches only that the key is the maker's. It says nothing about the software itself.

*The aim:* nothing gets full rights on your computer through gAudit unless its origin can be checked. You can still install whatever you like yourself; gAudit just will not do it blind.

## gAudit never suggests deleting

gAudit does not suggest deleting files, backups or copies of anything. When something private can be read by others, it suggests closing the access to it. It does not suggest removing packages either: taking one out can break what depends on it, and gAudit cannot yet undo that.

*The aim:* a fix should never cost you something you cannot get back.

## Your files stay yours

Reports are made on your computer and kept in memory only while gAudit is open. What gAudit finds about private files is shown as where a file is and who can reach it, never its contents.

*The aim:* checking your security should not itself become a way to leak it.
