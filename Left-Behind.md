## The problem

When you install, build, or try out applications with **Flatpak** or **Snap**, supporting components often remain on your disk after nothing uses them anymore. They are not apps you launch, so they never show up in your application menu, yet they continue sitting on the disk. Old ones may also contain unpatched flaws because nothing updates them anymore. This page explains how gAudit lists these leftover parts and how you can remove them if you want to. Because nothing runs from them directly, gAudit reports them as **recommendations** rather than **warnings**.

## What you can do

Removing them is always your decision—gAudit never removes anything itself. Each row in the report opens a page with the exact command for that item, ready to copy into a terminal. Remove one at a time, and leave an item alone if you are unsure about it. Most removed parts can be reinstalled later if the store still offers them, so take a closer look at very old items before deleting them.

For **Flatpak**, start with `flatpak uninstall --unused`. That removes everything Flatpak itself recognizes as unused and is the safest first step. Because it does not catch every leftover item, gAudit still lists whatever remains, and each item's page shows `flatpak uninstall --user` or `--system` followed by the item's type, name, architecture, and branch.

For **snaps**, the page shows `sudo snap remove` followed by the snap's name (which asks for your administrator password).

## Why they get left behind

For **Flatpak**, the report lists:

- **base apps**, which `flatpak-builder` copies into an app while building it;
- **SDKs** (software development kits) and their extensions that no app runs on;
- **runtimes** (shared sets of system libraries) that no installed app uses and that do not extend anything that is in use.

Supporting extensions that automatically follow whatever they extend—such as language packs, graphics drivers, and desktop themes—are excluded, because they belong to something still installed. Any extension explicitly named in an app's settings counts as used.

Flatpak treats a base app like a standalone application, and also keeps items installed manually even after nothing depends on them anymore. That is why `flatpak uninstall --unused` can leave some of them behind.

For **snaps**, leftover items are **base** snaps (minimal shared system layers) that no installed snap names as its base, and **content snaps** that contain no applications and whose content slots have no active connections.
