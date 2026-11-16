**Software sources** are where the system gets packages and updates from: the distribution's own archive, and any others you have set up. Each source is signed with its owner's **key**, and the system installs from it only what that key has signed. So adding a source means trusting whoever holds its key with full rights on your computer.

A **PPA** (Personal Package Archive) is a kind of software source on Ubuntu, hosted on Launchpad, where a person or a project publishes packages, often newer versions or programs Ubuntu does not have. Its name looks like `ppa:owner/name`.

gAudit reads two things here: the sources that are **set up**, and the lists the package manager has actually **fetched** from them. A source that is set up but not read gives you nothing, so both matter.

*The aim:* that every source you have set up actually delivers updates, and that security updates come from the distribution itself.

## The source of security updates

Security updates should come straight from the distribution: `security.ubuntu.com`, `archive.ubuntu.com`, `ports.ubuntu.com` or `esm.ubuntu.com` on Ubuntu, and `security.debian.org` or `deb.debian.org` on Debian. A security source from any other host, such as a country **mirror** (a copy of the archive closer to you), is a **warning**, because a mirror may lag behind and leave you without a fix that is already out.

Some releases have no separate security source at all (Debian unstable, for one). Then no row is shown.

*What you can do:* on Ubuntu, open *Software & Updates* and check where updates are downloaded from. A country mirror is fine for the rest, but security updates should come from the official hosts, which Ubuntu sets up by default.

## A source set up but never read

A source that is set up, but whose lists have never been fetched, is a **warning**: nothing from it gets updates. It often happens after a release upgrade, or when a source is added without looking for updates since.

The row names the source, and leads to **Read the Software Source**. Its step looks for updates, which fetches the lists from every source.

*What you can do:* run that step. If the source still cannot be read, the command's output shows why. Often a signing key is missing or has expired (the source's own page usually says how to get the new one), or the source no longer exists (then it can be removed in *Software & Updates*, under *Other Software*).

## Sources switched off at a release upgrade

When Ubuntu upgrades to a new release, it switches off sources it does not know (PPAs and other third-party sources), because they may not have packages for the new release yet. gAudit recognises these by the copy the upgrade keeps beside each one. A source you switched off yourself is not counted.

This is a **recommendation**, not a warning: it was done on purpose. Until such a source is switched on again, nothing from it gets updates. But switching it on before it has packages for your release only gives an error every time updates are looked for.

*What you can do:* before switching one on, check the source's own page (for a PPA, its page on Launchpad). It must list packages for **exactly this release**. Packages for older releases are not enough, and neither is the release listed with no packages in it. If it is not ready yet, wait and check again later.

**For a PPA**, the fix page has a step with `sudo add-apt-repository -y ppa:owner/name`. It sets the PPA up again for the release you run, with its signing key, and fetches its lists.

- gAudit runs it only for a PPA this computer had before, one the upgrade switched off. Nothing on your account can make it add a PPA of its own choosing.
- `add-apt-repository` reports success even when the PPA cannot be read. So afterwards gAudit checks that the PPA's lists for your release were actually fetched. If they were not, the page says the PPA most likely has nothing for this release yet, and how to switch it off again in *Software & Updates*, under *Other Software*. gAudit does not switch it off for you, since the file is not its own.

Other sources are switched on in *Software & Updates*, under *Other Software*. gAudit does not do it for them.

When you set a PPA up again, it is usually set up in a new file for the new release, and the old one stays switched off. gAudit sees that the PPA is on again and no longer lists it.

## Packages from a source that is switched off

A package's version sometimes names the release it was built for (`~ubuntu25.10.1`, `+deb12u1`). When that is older than the release you run, its row in [[Packages Without a Source|Updates-Packages-Without-a-Source]] says *built for Ubuntu 25.10*. If a source switched off at the upgrade was for that release, the row also says the package **probably came from** it. It is never certain, because the package manager does not record where a package came from.

*What you can do:* once that source has packages for your release and is switched on again, the package gets updates again by itself.
