These are the rules behind the choices gAudit makes. When a result surprises you, the reason is usually here. Each rule explains what the program does, why, and what it is meant to achieve.

## Checking without taking over

gAudit reads how the computer is set up: its settings, files, installed software, and running services. It reads these directly instead of relying on what other tools report, so an app configured one way while the system does another cannot mislead it.

It makes changes only when you ask for them, on a fix page, using a fixed operation that does exactly what the page shows. It never initiates a change on its own. Work that requires deep knowledge of a single tool, such as scanning individual folders for viruses, belongs in that tool.

You stay in charge of your computer. gAudit tells you what it sees, and the decisions are yours.

## How findings are graded

gAudit keeps the grading simple and avoids false alarms:

- **Warning**: something is wrong and should be fixed, such as security updates waiting, a key file others can read, or no firewall in front of a network service. Warnings raise the group's status on Home and open a fix page.
- **Recommendation**: something that may be turned off or left a certain way for a good reason, such as installing updates by hand, a program you update yourself, or a software source switched off during a release upgrade. The program mentions it once in the report and leaves it at that. Recommendations never appear on Home.
- **Check mark**: nothing wrong was found, shown so you also see what is in order. A check mark means no signs of trouble were seen, not that the computer is proven safe.
- **Unknown**: gAudit could not find out. It never guesses when data is missing or unreadable.
- **Not supported on this system yet**: gAudit does not know how to run this check on your kind of system, so it was not tried. That differs from unknown, where it tried and could not tell.

When gAudit warns you, it matters, because a tool that complains about everything soon gets ignored even when it is right. If you disagree with a recommendation, leave it as it is; the program will not keep asking.

## No threat levels

gAudit tells you who can reach what. Examples are that every account on the computer can read a file, or that nothing updates a package. It never tries to rate how likely an attack is. Judging likelihood takes knowledge about the computer, its users, and its surroundings that the program cannot have, and a guess dressed up as a number helps no one.

For the same reason, no warning is softened based on how you use the computer ("only I use it"). What is reachable is reachable.

This gives you facts you can verify and act on, rather than a score you have to take on trust. Whether a finding matters for your household is up to you, and the fix pages give you what you need to decide.

## "Probably" means probably

Where the computer keeps no record, gAudit says "probably" and goes no further. For example, the [[package manager|Glossary#package-manager]] (the part of the system that installs and updates programs) does not record where a package came from, so "probably left over from an older release" is a rule of thumb, and the program labels it as such.

When gAudit cannot find something out at all, it says [[unknown|Glossary#unknown]] instead of guessing.

That way you can trust what gAudit states as fact, and you know when to take a closer look yourself.

## Only the switch asks for your password

Some checks and fixes need [[administrator rights|Glossary#administrator-rights]], the permission to read and change parts of the system that belong to everyone, which is why your password is required. gAudit never opens a password dialog on its own. A check that needs your password pauses and waits, and the switch in the header bar gets a colored disc behind it. Only when you press that switch are you asked for your password, and then every waiting check proceeds.

While the password dialog is open, the program changes nothing that could steal focus from it, so what you type always goes into the password field.

Administrator rights last for two minutes after the last task that needed them, and for at most thirty minutes in total. The switch always shows whether gAudit currently holds them, and you can drop them immediately from there.

That helps you build the habit of entering your password only after pressing gAudit's own switch, never because a dialog appeared out of nowhere. A sudden password prompt is a classic trick used by malicious software; this habit makes a fake prompt easier to spot, even outside gAudit.

## What you see is what runs

A fix page shows the exact command it will run, options and all, and explains in plain words what each part does. When a field has a run button, pressing the button and copying the command into a terminal do the exact same thing.

Every command with a run button starts one fixed program directly, without passing the command through a command shell, and never links several commands together. A shell interprets special characters, which makes it harder to guarantee that only what is shown will run. A fix that requires several commands is therefore shown step by step, each on its own. Commands meant only for copying into a terminal can still use pipes, redirection, or filename patterns, because gAudit never runs them itself.

A run button turns gray once it finishes, whatever the outcome. Commands like these are usually meant to run once, and running them twice could cause problems.

You know what will happen before it happens. If you want to learn how it works, the command is right there to read, copy, and look up.

## Never installing what cannot be verified

Installing a package means running its creator's scripts with full administrator rights. Anyone can put a package on a website, so the way to know who made one is a [[signature|Glossary#signature]]: a cryptographic mark made with the creator's secret [[key|Glossary#key]], which anyone can verify against their public key. gAudit installs a downloaded package only when:

- it is **signed** with a creator's key that gAudit recognizes by its [[fingerprint|Glossary#fingerprint]] (a short code identifying one specific key);
- every part of the package matches what the signature lists;
- it is the package and version that were requested, and newer than the one currently installed.

An unsigned package is never installed through gAudit, no matter how popular the program (Discord is one example). If a signature verifies, but uses a weaker method than expected (Zoom's uses SHA-1), the choice is yours: the program shows what it checked and what is weaker, and offers "Install Anyway". See [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]].

When gAudit lists a creator's key, it vouches only that the key belongs to that creator. It says nothing about the software itself.

Nothing gains full rights on your computer through gAudit unless its origin can be verified. You can still install whatever you like yourself; gAudit simply will not do it blind.

## Never suggesting deletion

gAudit does not suggest deleting files, backups, or copies of anything. When something private can be read by others, it suggests tightening access to it instead. It does not suggest removing packages either: removing one can break other software that depends on it, and gAudit cannot yet undo that.

A fix should never cost you something you cannot get back.

## Your files stay yours

Reports are generated on your computer and kept in memory only while gAudit is open. When the program finds a private file that others can read, it reports only where the file is and who can reach it. It never reports what the file contains.

Checking your security should never become a way to leak it.
