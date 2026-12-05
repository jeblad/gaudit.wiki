Part of [[Updates]].

## What this group is about

Most programs on a Linux computer come from a **software source**: a place where your system's **package manager** fetches programs and updates, signed by whoever runs that source. When a program comes from a software source, the system keeps it up to date alongside everything else, and you never have to think about it.

Some programs are not distributed that way. Instead, you download a **package** (the program and its files, ready to install) from the developer's website and install it yourself. Nothing updates it afterward, even when a security fix is released. gAudit recognizes a few common ones and lists them in their own group in the **Updates** report, *Programs you update yourself*.

These rows start as **recommendations**, not **warnings**, because you chose the package intentionally and may have a good reason for using it. A row turns into a warning only if you ask gAudit to check for a newer version and one is available.

*The aim:* you know which programs depend on you for updates, and you have a safe, clear way to keep them current or switch to a version that updates automatically.

## Packages you download yourself

gAudit identifies these packages by both their name *and* their creator (the maintainer field inside the package), so an unrelated package with the same name is not mistaken for them.

Each one has its own page in gAudit with up to three buttons, shown in sequence:

1. **Check for a New Version** asks the developer's download address what the latest version is. It sends one small request and downloads nothing. gAudit never checks over the network on its own. It does so only when you press this button.
2. **Install** appears only when a newer version is available and the developer signs its package. It downloads, verifies, and installs the package. Because installing software requires **administrator rights**, the action waits until you use the switch in the header bar and enter your password.
3. **Install Anyway** appears only when the package verifies cleanly, but its signature uses a weaker method than expected. The page explains what was verified and what is weaker, leaving the choice to you. Use the back button if you decide not to install it.

Once a button completes its step, it turns gray. Reopen the page if you want to start over.

### What gAudit checks before installing

A **signature** is a cryptographic mark the developer puts on a package using their secret **key**. Anyone can check it against the developer's public key; if even one byte of the package was altered, or someone else built it, the check fails. gAudit stores the public keys of the developers it installs software from, identified by their **fingerprint** (a short code that uniquely names a key).

The package is downloaded under your own user account, then copied into a folder only the administrator can write to, so nothing running on your account can swap it out mid-check. On that protected copy, gAudit verifies that:

- it is signed with the developer's key that gAudit expects;
- every part of the package matches what the signature lists;
- it is the exact package and version requested;
- that version is newer than the one currently installed.

Only then is that exact copy installed using your system's package manager (`apt`). Both the original download and the protected copy are removed afterward, whatever the outcome.

### Zoom

Zoom distributes its package only as a manual download from its website, so the system never updates it automatically.

Zoom signs its package. gAudit includes Zoom's key, `84C3 65D6 CC9A 4886 CA92 6BCC 4F21 9739 9706 AC24`, which Zoom publishes on its download page and uses from version 6.7.5 onward. However, that signature uses **SHA-1**, an older method that `apt` no longer accepts for software sources. So gAudit verifies everything else it can, shows you what passed, and offers **Install Anyway**.

### Discord

Discord also distributes its package only as a download from its website, so the system never updates it.

**Discord does not sign its package.** There is no signature inside the file and none published alongside it (checked on version 1.0.169). gAudit can tell you when a newer version is out and link you to the download page, but it **never installs it**, because nothing proves who created the package.

This is intentional, not a bug. Installing a package runs the creator's install scripts with full administrator rights, and gAudit will only do that for packages whose origin it can verify.

*What you can do:* when gAudit reports a newer version, download Discord from its website and install it yourself, or switch to a format that updates automatically (see below).

### Why gAudit handles these packages this way

The best way to keep a program current is through a **software source**, so your system updates it with everything else. Look for a source provided by the developer or someone you trust. Keep in mind that a software source's signing key controls what gets installed with full system rights, so adding a source means trusting whoever holds that key. gAudit does not suggest third-party sources.

A **Flatpak** or **snap** version of the program is another alternative. Both are package formats that update separately from the system's main packages. On Flathub, the main store for Flatpak apps, a "Verified" badge (a blue checkmark that explains itself when you hover over it) means the app is published by the original developer or someone they authorized (who may be community maintainers). "Unverified," or no badge, means someone else packages and publishes it. [OBS Studio](https://flathub.org/en/apps/com.obsproject.Studio) is an example of a verified app, while [VLC](https://flathub.org/en/apps/org.videolan.VLC) is unverified.

Checking for and installing downloaded packages inside gAudit is meant only as a **fallback** for software without a proper source. Requiring an extra click is deliberate: manually downloaded packages should not feel just as effortless as software that keeps itself up to date.

## Local copies of a developer's source

Some vendors distribute a "local" installer: a package that places a static copy of their software repository directly on your disk and configures the system to use it. Because that local copy never changes on its own, nothing installed from it ever receives updates.

**Example: NVIDIA CUDA.** The *deb (local)* installer puts a repository copy in `/var/cuda-repo-<release>-<version>-local`. gAudit groups this into a single row for the product. The row shows how many packages came from it, so the report is not cluttered with one row per package.

The page for it:

- recommends NVIDIA's **network source** (the *deb (network)* installer on NVIDIA's download page) if one exists for your exact distribution release, so CUDA gets updates through the system. NVIDIA's versioned packages (such as `cuda-toolkit-13-3`) let you stay on one release line while still getting fixes;
- tells you plainly if NVIDIA does not yet offer a network source for your release;
- offers the source for the previous release, but only if you ask for it. gAudit does not recommend that option, because a source built for an older release was tested against that older release's libraries. The choice is yours.

gAudit never downloads or installs anything for CUDA.

*What you can do:* if you need to stay pinned to one CUDA version for a project, keeping the local copy makes sense, and the row remains a recommendation. Otherwise, switch to NVIDIA's network source when one is available for your release.

## Packages kept updated by another program

Some applications install an extra system package themselves and replace it whenever the application updates. That helper package does have a source, but not one the system's package manager uses.

**Example: ClamUI.** ClamUI, a graphical interface for virus scanning, installs its own helper package (`clamui-privileged-helper`) and updates it whenever ClamUI itself is updated. gAudit marks the helper as fine as long as ClamUI is installed. If you remove ClamUI, the helper is left behind with nothing to update it, and gAudit points that out.

*What you can do:* nothing, as long as ClamUI is installed. If you have removed ClamUI, the helper is no longer needed.

## Something here looks wrong?

If gAudit places a program in this group by mistake, or misses one that belongs there, please [open an issue](https://github.com/jeblad/gaudit/issues) and include the package name along with the output of `dpkg -s <package> | grep -E '^(Version|Maintainer)'`.
