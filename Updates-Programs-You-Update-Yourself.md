Some programs come as a package you download yourself, with no software source behind it, so the system never updates them. gAudit knows a few common ones and shows them in a group of their own.

## Packages you download yourself

<!-- Known by name and maker. Check for a New Version asks the maker's page; Install downloads, checks and installs, only when the maker signs the package. -->

### Zoom

<!-- Signed by Zoom (key fingerprint 84C3 65D6 …), but with SHA-1, an older method apt no longer accepts for software sources: gAudit shows what it checked and leaves the choice to you, Install Anyway. -->

### Discord

<!-- Discord does not sign its package. gAudit can tell you a newer version is out, but cannot check who made the package, so it never installs it. This is deliberate, not a bug. -->

### Why gAudit does it this way

<!-- A software source is better: then the system updates the program with everything else. A Flatpak or snap may be an alternative; look for the Verified mark. Installing as root what nobody can check is what gAudit will not do. -->

## Local copies of a maker's source

<!-- Example: NVIDIA's CUDA "deb (local)" installer: a copy that never changes. Network source for this release, or the one before on an explicit click; gAudit does not recommend a source made for another release. -->

## Packages another program keeps up to date

<!-- Example: ClamUI installs and updates its own helper. Fine while ClamUI is installed. -->
