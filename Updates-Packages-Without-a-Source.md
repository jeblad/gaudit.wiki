Part of [[Updates]].

## The problem

An installed **package** (a program and its files) that no **software source** offers receives no updates. (A software source is where your system fetches packages and updates; see [[Software Sources|Updates-Software-Sources]].) Without a source, the package stays at the same version indefinitely, even when a security fix comes out. Because it usually keeps working, it can go unnoticed for years.

gAudit finds these packages in its **Updates** check by comparing what is installed with the package lists fetched from your software sources, using the same rules as your **package manager**, including any **pinning** (rules you may have set up to prefer one source over another).

The program sorts these packages into groups, because the reason a package has no source determines what you can do about it. The Updates report shows one row per group, and each row opens a list of the packages in that group. On gAudit's **Home** page, they are combined into one summary row.

Versioned Linux kernel packages are excluded: older kernels are kept on purpose as a fallback in case a new kernel fails to start.

*The aim:* nothing on your computer quietly falls out of date without your knowing.

## Newer than the software source

A software source offers this package, but only in an older version than the one you have installed. No update will reach it until the source catches up and passes that version. That may never happen. This is the group that matters most.

*Example:* a program downloaded from its own website (OpenRGB used to be one) is often newer than the version in Ubuntu's archive. The system then keeps the downloaded version and never updates it.

*What you can do:* install the program from a source that keeps it up to date, such as the developer's own software source (if one exists), a Flatpak or a snap. Whether to remove the downloaded package afterward is your call; see *What helps you judge a package* below.

## Probably left over from an older release

The distribution originally built this package, but no longer offers it. This usually happens after a **release upgrade** (moving to a newer version of the distribution, such as Ubuntu 26.04 to 26.10), when a package is dropped from the new release. gAudit identifies this group by looking at who maintains the package. This is a rule of thumb, which is why the label says *probably*.

*What you can do:* often nothing urgent. The details listed for each package (described below) help you decide whether you still need it. The program does not make that decision for you.

## From other places

None of the software sources this computer has fetched lists from offers the package. It may be a package you downloaded manually, or it may belong to a source that is configured but currently unreadable (see [[Software Sources|Updates-Software-Sources]]).

*What you can do:* check the *Where updates come from* section of the report first. An unreadable software source is often the cause, and fixing it brings updates back.

## Updates kept from the release before

Your distribution issued an update for your previous release (for example, a security fix for Ubuntu 26.04), you installed it, and then you upgraded to a new release. Because the new release shipped an older version number of that package, the previous update stays installed until the new release issues a newer version.

*Example:* `libx11-6 2:1.8.13-1ubuntu0.1`, an update for Ubuntu 26.04, stays installed after upgrading to 26.10, which shipped with `2:1.8.13-1`.

This is **not a problem**, so gAudit shows it as a **recommendation** (a note rather than a warning) and does not count it on Home. That kept update may include a security fix or bug fix the new release does not have yet. It is impossible to tell which from the computer alone, because the package manager does not record where a package came from, and the old release's package lists are gone after the upgrade. The program recognizes these packages using four clues together: the installed version is newer than the source, it was built by the distribution, it uses the distribution's update version format, and it was installed before the last release upgrade. Again, that is why it says *probably*.

*What you can do:* nothing. Once the new release gets its own update, it will replace the older one automatically.

## Not in these groups

Some packages without a source are listed separately because they are kept current another way or need extra explanation: see [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]] (covering Zoom, Discord, NVIDIA CUDA, and ClamUI's helper).

## What helps you judge a package

Removing a package can break other software, so for each package in these lists, gAudit shows facts that help you judge it, and never advice to remove it:

- **Probably replaced by a Flatpak or snap**: the same program is installed as a Flatpak or snap as well, so the old package may no longer be needed;
- **What depends on it**: how many installed packages rely on it, along with the first few names. For an app you launch yourself, having nothing depend on it is normal, so that is omitted;
- **Installed on purpose or as a dependency** (pulled in automatically because another package needed it);
- **When it was last installed or updated**;
- **Built for an older release**, if its version number shows it, along with the software source it **probably came from** (such as one disabled during a release upgrade).

gAudit never recommends removing packages. Uninstalling one can take other software with it, and the program cannot yet track and undo those removals. If you decide to remove a package yourself, remove one at a time and check that everything still works before moving on to the next.
