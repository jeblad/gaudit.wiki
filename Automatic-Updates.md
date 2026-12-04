## The problem

A security fix helps only if it actually arrives on your computer. Because most people do not remember to update apps manually every week, what matters is whether something updates them for you. This page explains how gAudit checks whether your **Flatpak** apps and **snaps** are being kept up to date, and how to set up automatic updates where nothing handles them yet. gAudit checks the real effect on the system—whether updates are waiting and whether anything was updated recently—rather than trusting a single app's settings.

## What you can do

**Flatpak apps.** If gAudit reports that nothing updates your Flatpak apps, open that row. It takes you to a setup page offering an update timer with four fixed schedules: every day, about every two days, every week, or about every two weeks. *Every week* is suggested by default.

Keep one limitation in mind before enabling a timer: Flatpak installs updates even when a new version requests additional permissions, and it has no option to hold those updates back. That is why gAudit's Flatpak report shows what every app can reach, and why the timer page notes this clearly too.

With that in mind, pick how often you want Flatpak to update and press *Apply*. *Undo* restores whatever was configured when you opened the page. Flatpak separates apps installed *for you only* from apps installed *for all users* of the computer: the timer for your own apps runs under your user account, while the timer for system-wide apps runs as the system and waits until you grant **administrator rights** with the switch in gAudit's header bar.

To update right away, the page also shows `flatpak update` to copy into a terminal.

**Snaps.** Nothing needs to be configured here, because `snapd` (the service that manages snaps) updates—or **refreshes**—them automatically. If gAudit reports that `snapd` is not responding, snaps are not being updated until the service runs again. In the meantime, you can update manually with `sudo snap refresh`.

## How gAudit checks this

Flatpak includes no built-in update timer of its own. Desktop stores such as GNOME Software and KDE Discover update Flatpak apps while they are running, but not every system uses them (Ubuntu's App Center, for instance, updates snaps only). gAudit therefore checks whether updates are waiting and when any Flatpak app or runtime was last installed or updated. If updates have been waiting for more than two weeks with no updates installed in that time, gAudit raises a **warning** regardless of what timer or store is configured, because updates are clearly not happening. If nothing is configured to update Flatpak apps and none are waiting yet, gAudit shows a **recommendation** (a suggestion rather than a warning). When automatic updates are working, the report shows which tool or timer handles them.

For snaps, gAudit checks that `snapd` responds, that at least one snap was refreshed within the past week, and that automatic refreshes are not paused system-wide, raising a warning if any of those checks fail. Updates for regular system packages from your distribution's **software sources** use a separate mechanism, covered in [[Updates]].
