Most programs on a Linux computer come from a **software source**: a place the system fetches packages and updates from, signed by whoever runs it. When a program comes from a source, the system keeps it up to date along with everything else, and you never have to think about it.

Some programs do not come that way. You download a **package** (the program and its files, ready to install) from the maker's website and install it yourself, and nothing updates it afterwards, not even when a security fix comes out. gAudit knows a few common ones and shows them in their own group in the Updates report, *Programs you update yourself*.

These rows are **recommendations**, not warnings. You chose the package, and there may be a good reason for it. A row becomes a warning only when you have asked gAudit to look for a newer version and one is out.

*The aim:* that you know which programs depend on you for their updates, and have an easy, safe way to keep them current, or to move them to a way that updates itself.

## Packages you download yourself

gAudit recognises such a package by its name *and* by who made it (the maker's name inside the package), so a different package that happens to have the same name is not mistaken for it.

Each one has its own page in gAudit, with up to three buttons, in this order:

1. **Check for a New Version** asks the maker's download address which version is the newest. It sends one small request and downloads nothing. gAudit never does this by itself, only when you press the button.
2. **Install** appears only when a newer version is out and the maker signs its package. It downloads the package, checks it, and installs it. It needs administrator rights, so you are asked to use the switch beside the title.
3. **Install Anyway** appears only when the package checks out but its signature is weaker than expected. The page tells you what was checked and what is weaker, and the choice is yours. The back button is the way out.

Once a button has done its job, it goes grey. Open the page again to start over.

### What gAudit checks before it installs anything

A **signature** is a mark the maker puts on the package with its secret **key**. Anyone can check it against the maker's public key, and if one byte of the package was changed, or someone else made it, the check fails. gAudit knows the public keys of the makers it installs for, by their **fingerprint** (a short code that identifies one key).

The package is downloaded as you, then copied into a folder only the administrator can write to, so nothing on your account can swap it out in between. On that copy, gAudit checks that:

- it is signed, and the signature was made with the maker's key that gAudit knows;
- every part of the package matches what the signature lists;
- it is the package and the version that was asked for;
- that version is newer than the one installed.

Only then is that exact copy installed, with the system's own package manager. The download and the copy are removed afterwards, whatever happened.

### Zoom

Zoom offers its package only as a download from its website, so the system never updates it.

Zoom signs its package. gAudit knows Zoom's key, `84C3 65D6 CC9A 4886 CA92 6BCC 4F21 9739 9706 AC24`, which Zoom announces on its download page and uses from version 6.7.5 on. The signature uses **SHA-1**, an older method that apt (the system's own package manager) no longer accepts for software sources. So gAudit checks everything it can, shows you what it checked, and offers **Install Anyway**.

### Discord

Discord offers its package only as a download from its website, so the system never updates it.

**Discord does not sign its package.** There is no signature inside it and none published beside it (checked on version 1.0.169). gAudit can tell you that a newer version is out and where to download it, but it **never installs it**, because nothing can show who made the package.

This is deliberate, not a bug. Installing a package means running its maker's scripts with full administrator rights. gAudit will do that only for a package whose maker it can check.

*What you can do:* download Discord from its own page and install it yourself when gAudit says a newer version is out, or use another way to get it that updates itself (see below).

### Why gAudit does it this way

The best way to keep a program up to date is a **software source**: then the system updates it with everything else, and you do not have to remember it. Look for one from the maker itself, or from someone you trust. Keep in mind that the key of a source decides what gets installed on your computer, so choosing a source is choosing whom to trust. gAudit does not suggest third-party sources.

A **Flatpak** or **snap** of the program may be an alternative. Both are ways of installing programs that update themselves, separately from the system's packages. On Flathub, the main place to get Flatpaks, the mark “Verified” (a blue badge with a tick, which explains itself when you hold the pointer over it) means it is published by the maker, or by someone the maker has authorized (who may be volunteers who keep it up to date); where the page says “Unverified”, or has no mark, someone else publishes it. [OBS Studio](https://flathub.org/en/apps/com.obsproject.Studio) is an example of a verified app, [VLC](https://flathub.org/en/apps/org.videolan.VLC) of one that is not.

Checking for a new version and installing it from gAudit is a **fallback** for a package without a source. It takes a click on purpose: a downloaded package should not feel as easy as one that keeps itself up to date.

## Local copies of a maker's source

Some makers offer a "local" installer: a package that puts a copy of the maker's software source on your disk and sets it up. That copy never changes, so nothing installed from it gets updates.

**Example: NVIDIA CUDA.** The *deb (local)* installer puts a copy in `/var/cuda-repo-<release>-<version>-local`. gAudit shows it as one row for the product, with how many packages came from it, rather than one row per package.

The page for it:

- recommends NVIDIA's **network source** (the *deb (network)* installer on NVIDIA's download page) if NVIDIA has one for exactly the release you run, so CUDA gets updates through the system. NVIDIA's version packages (such as `cuda-toolkit-13-3`) let you stay on one version while still getting its fixes;
- says so plainly if NVIDIA has no source for your release yet;
- offers, only if you click for it, the source for the release just before yours. gAudit does not recommend this: a source made for another release was made and tested against that release's libraries. The choice is yours.

gAudit never downloads or installs anything for CUDA.

*What you can do:* if you need to stay on one CUDA version for a project, that is a fine reason to keep the local copy; the row stays a recommendation. Otherwise, switch to NVIDIA's network source when there is one for your release.

## Packages another program keeps up to date

Some programs install a package on the system themselves, and replace it when they are updated. Such a package has a source, just not the system's.

**Example: ClamUI.** ClamUI, a program for virus scanning, installs its own helper, `clamui-privileged-helper`, and installs the matching version when ClamUI itself is updated. gAudit shows the helper as fine while ClamUI is installed. If ClamUI is removed, the helper is left behind with nothing to update it, and gAudit says so.

*What you can do:* nothing while ClamUI is installed. If you have removed ClamUI, the helper is no longer needed by it.

## Something here looks wrong?

If gAudit puts a program in this group that should not be there, or misses one that should, please open an issue and include the package's name and the output of `dpkg -s <package> | grep -E '^(Version|Maintainer)'`.
