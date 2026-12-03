## The problem

When you install, build or try out a program, parts often come along that nothing uses afterwards. They are not apps you start, so they do not show up in your list of programs, but they sit on the disk. Old ones may also carry flaws that nobody fixes, since nothing keeps them updated. This page is about those left-over parts, and about removing them. Nothing runs from them, so the report counts them as a recommendation, never as a warning.

## What you can do

Removing is your choice, and gAudit removes nothing itself. Each row opens a page with the exact command for that part, ready to copy into a terminal. Take them one at a time, and leave a part alone if you are not sure about it. A removed part can usually be installed again, as long as the place it came from still offers it, so look at a very old part before you remove it.

For Flatpak, start with `flatpak uninstall --unused`. It removes what Flatpak itself sees as unused, and it is the safest first step. It does not always catch everything, so the parts it leaves are still listed, and each one's page gives `flatpak uninstall --user` or `--system`, followed by the kind, name, architecture and branch of that part.

For snaps, the page gives `sudo snap remove` followed by the name. It asks for your administrator password.

## Why they are left behind

For Flatpak, the report lists these parts:

- base apps, which flatpak-builder copies into an app it builds;
- SDKs and their extensions that no app runs on;
- runtimes that no installed app uses and that are not extensions of one that is.

Parts that follow what they extend, such as locales, GL drivers and themes, are not listed, since they belong to something that is still there. An extension that an app names in its own settings counts as used.

Flatpak counts a base app as an app, and keeps anything that was installed on its own, even when nothing needs it any more. That is why `flatpak uninstall --unused` leaves some of these behind.

For snaps, the parts are bases that no snap names, and content snaps with no programs whose content nothing is connected to.
