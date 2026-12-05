Part of [[Updates]].

## What software sources are

**Software sources** are where your system's **package manager** gets **packages** (programs and their files) and updates. A source is your distribution's own archive or an extra one you have added. Each source is signed with its owner's **key**, and the system installs only what that key has signed. Adding a software source therefore means trusting whoever holds its key with full rights on your computer.

A **PPA** (Personal Package Archive) is a type of software source for Ubuntu, hosted on Launchpad. An individual or project publishes packages there, often newer versions or programs Ubuntu does not ship. A PPA's address looks like `ppa:owner/name`.

In its **Updates** check, gAudit checks which sources are **configured** and which package lists the package manager has actually **fetched** from them. A source that is configured but never read delivers no updates, so both matter.

*The aim:* every software source you have set up actually delivers updates, and security updates come straight from your distribution.

## The source of security updates

Security updates should come directly from the distribution's official servers: `security.ubuntu.com`, `archive.ubuntu.com`, `ports.ubuntu.com`, or `esm.ubuntu.com` on Ubuntu, and `security.debian.org` or `deb.debian.org` on Debian. A security source pointing to any other host, such as a local country **mirror** (a copy of the archive hosted closer to you), raises a **warning**, because a mirror can lag behind and leave you without a security fix that is already out.

Some releases have no separate security source at all (Debian unstable, for instance). In that case, no row is shown.

*What you can do:* on Ubuntu, open *Software & Updates* and check where updates are downloaded from. Using a local mirror is fine for ordinary updates, but security updates should come from the official servers, which Ubuntu sets by default.

## A source configured but never read

A software source that is configured, yet has never had its package lists fetched, raises a **warning**: nothing installed from it will receive updates. This often happens after a release upgrade, or when a source is added without refreshing updates afterward.

The row names the source and opens **Read the Software Source**. Its step checks for updates, which fetches package lists from every configured source.

*What you can do:* run that step. If the source still cannot be read, the command's output explains why. Common causes are a missing or expired signing key (the source's own website usually explains how to install the new key), or a source that no longer exists (which you can remove in *Software & Updates* under the *Other Software* tab).

## Sources switched off at a release upgrade

When Ubuntu upgrades to a new release, it disables third-party sources it does not recognize (such as PPAs), because they may not carry packages for the new release yet. gAudit recognizes these from the backup copy the upgrader leaves beside each source file. A source you disabled yourself is not flagged.

This is shown as a **recommendation**, not a warning, because disabling them was intentional. Until such a source is turned back on, however, nothing from it gets updates. On the other hand, re-enabling a source before it publishes packages for your new release only causes errors every time the system checks for updates.

*What you can do:* before turning a source back on, check its page (for a PPA, its page on Launchpad) to confirm it lists packages for **your exact release**. Packages for an older release will not work, nor does an empty listing for the new release. If it is not ready yet, wait and check again later.

**For a PPA**, the fix page provides a step running `sudo add-apt-repository -y ppa:owner/name`. That sets up the PPA again for your current release, installs its signing key, and fetches its package lists.

- gAudit only offers this for a PPA your computer already had and the upgrade disabled. Nothing running on your user account can trick it into adding an arbitrary PPA.
- `add-apt-repository` exits without error even when a PPA has no readable lists for your release. Afterward, gAudit checks whether lists for your release were actually fetched. If not, the page explains that the PPA likely does not support this release yet and shows how to turn it off again in *Software & Updates* under *Other Software*. gAudit does not disable it automatically, because the file does not belong to gAudit.

Other third-party sources can be turned back on in *Software & Updates* under *Other Software*; gAudit does not modify them.

When you re-enable a PPA, it is usually written to a new file for the new release while the old file remains disabled. gAudit sees that the PPA is active again and stops listing it here.

## Packages from a switched-off source

A package's version string sometimes includes the release it was built for (such as `~ubuntu25.10.1` or `+deb12u1`). When that release is older than the one you are running, its entry under [[Packages Without a Source|Updates-Packages-Without-a-Source]] notes *built for Ubuntu 25.10*. If a source disabled during the upgrade matched that release, the row also says the package **probably came from** it. This is never certain, because the package manager does not record which source each package came from.

*What you can do:* once that software source publishes packages for your current release and you turn it back on, the package will resume receiving updates on its own.
