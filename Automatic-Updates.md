## The problem

A fix helps only when it arrives. Most people do not update by hand, so what counts is whether something does it for you. This page is about whether something keeps your Flatpak apps and snaps updated, and about setting it up where nothing does. The program looks at the effect, not at which tool does the work: are updates waiting, and has anything been installed lately?

## What you can do

**Flatpak apps.** If the report says that nothing updates them, open the row. It leads to a page that offers a timer, with four fixed choices: every day, about every two days, every week or about every two weeks. Every week is suggested.

Know this before you set a timer: Flatpak installs an update even when it gives the app new permissions, and it has no way to hold those back. That is why the report shows what each app may reach, and why the page says so too.

With that in mind, choose how often, and press *Apply* to set it up. *Undo* puts back what the page opened with. Flatpak keeps apps installed for you only apart from apps installed for all users of the computer. The timer for your own apps runs as you. The timer for the apps installed for all users runs as the system, so it asks for your administrator password.

To update right now, the page shows `flatpak update` to copy into a terminal.

**Snaps.** There is nothing to set up, because snapd, the service that installs and runs snaps, refreshes them by itself. If the report says snapd does not answer, nothing is updating the snaps until it runs again. You can update by hand meanwhile with `sudo snap refresh`.

## Why it works like this

Flatpak has no timer of its own. GNOME Software and KDE's Discover update Flatpak apps while they run, but not every system has one, and Ubuntu's App Center updates snaps only. The program therefore reads what is waiting and when anything was last installed. Updates that have waited for more than two weeks, with nothing installed in that time, are a warning whatever is set up, since that is the effect not happening. Nothing set up, with nothing waiting, is a recommendation. When it is seen to happen, the report says what does it.

For snaps the program checks that snapd answers, that something was refreshed within the last week, and that refreshes are not held back for every snap, and warns when one of these fails. Packages from the distribution's own software sources are updated by another mechanism, covered under [[Updates]].
