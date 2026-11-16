An installed package that no **software source** offers gets no updates. (A software source is a place the system fetches packages and updates from; see [[Software Sources|Updates-Software-Sources]].) Such a package stays at the version it has, also when a security fix comes out. It usually still works, which is why it goes unnoticed for years.

gAudit finds such packages by comparing what is installed with the lists of what your software sources offer, the same way the package manager does (including any **pinning**, rules you may have set up about which source to prefer).

gAudit sorts them into groups, because the reason matters for what you can do. The report shows a row per group, and each row leads to a page listing that group's packages. Home shows one summary row.

Versioned kernel packages are left out: old kernels are kept on purpose, as a fallback if a new one does not start.

*The aim:* that nothing on the computer quietly falls out of date without anyone knowing.

## Newer than the software source

A source offers the package, but only in a lower version than the one installed. No update reaches it until the source passes that version, which may be never. This is the group that matters most.

*Example:* a program downloaded from its own website (OpenRGB was one) is often newer than the version Ubuntu offers. The system then keeps the downloaded one and never updates it.

*What you can do:* get the program from a source that keeps it up to date: the maker's own software source if it has one, or a Flatpak or snap. Whether the downloaded package should then go is your call; see *What helps you judge a package* below.

## Probably left over from an older release

The distribution made the package, but no longer offers it. This usually happens after a **release upgrade** (moving to a new version of the distribution, such as Ubuntu 26.04 to 26.10), when a package is dropped from the new release. gAudit tells this group apart by who made the package, which is a rule of thumb, hence *probably*.

*What you can do:* often nothing urgent. What the list says about each package (below) helps you judge whether it is still needed. gAudit does not decide that for you.

## From other places

No software source this computer has fetched lists from offers the package. It may be a package you downloaded, or come from a source that is set up but cannot be read (see [[Software Sources|Updates-Software-Sources]]).

*What you can do:* check the *Where updates come from* section of the report first: a source that cannot be read is often the cause, and fixing it brings the updates back.

## Updates kept from the release before

The distribution made an update for the release you had before (for example a security fix for Ubuntu 26.04), you installed it, and then upgraded. The new release shipped an older version of the same package, so the update stays until the new release passes it.

*Example:* `libx11-6 2:1.8.13-1ubuntu0.1`, an update for Ubuntu 26.04, stays after upgrading to 26.10, which has `2:1.8.13-1`.

This is **not a problem**, so it is a recommendation and not counted on Home. Such an update may carry a security fix or a bug fix the new release does not have yet. Which of the two cannot be told from the computer, because the package manager does not record where a package came from, and the old release's lists are gone after the upgrade. gAudit recognises these by four signs together: newer than the source, made by the distribution, versioned the way updates are, and installed before the last release upgrade. Hence *probably*.

*What you can do:* nothing. When the new release gets its own update, it will replace the old one by itself.

## Not in these groups

Some packages without a source are shown elsewhere, because they are kept up to date in another way, or because there is more to say about them: see [[Programs You Update Yourself|Updates-Programs-You-Update-Yourself]] (Zoom, Discord, NVIDIA CUDA, ClamUI's helper).

## What helps you judge a package

Removing a package can break something, so for each package the list shows what can be found out, never advice:

- **Probably replaced by a Flatpak or snap**: the same program is installed that way too, so the old package may no longer be needed;
- **What depends on it**: how many installed packages need it, and the first of them. For a program you start yourself, nothing depending on it is normal, so that is not said;
- **Installed on purpose or as a dependency** (pulled in because something else needed it);
- **When it was last installed or updated**;
- **Built for an older release**, when its version says so, and the software source it **probably came from** (one switched off when the release was upgraded).

gAudit does not suggest removing packages. Taking one out can break what depends on it, and gAudit cannot yet track what a removal takes with it and undo it. If you remove one yourself, do it one package at a time, and check that everything still works before the next.
