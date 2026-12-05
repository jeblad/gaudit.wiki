Part of [[AppImage]].

## The problem

An **AppImage** (a standalone application file) without **update information** cannot be updated by an AppImage updater tool. Someone has to check for newer versions manually, and nothing reminds you to do it. That is why gAudit flags missing update information as a **warning**.

## What you can do

Check for a newer version yourself. Switching to a **package** from your distribution or the developer's **software source**, or to a **Flatpak** or **snap**, is best because your system then keeps the application updated automatically. Otherwise, check the application's website and download the newest AppImage.

The detail page for each AppImage in gAudit provides links that open in your browser when clicked: the application's home page, and its update location if one is embedded in the file. For applications built with Electron, gAudit also reads the update repository listed inside the AppImage's `app-update.yml` file. When no address is embedded at all, the page offers two web searches instead. gAudit cannot verify which search result belongs to the official project.

You can also ask the project's developers to embed update information in future releases; the standard AppImage build tools support adding it automatically.

## Why missing update information is a warning

The AppImage specification allows an AppImage to store a short string of update information inside the file telling updater tools where to check for new versions. It defines three formats:

- `zsync`: points to a direct download URL;
- `gh-releases-zsync`: points to a project's releases on GitHub;
- `pling-v1-zsync`: points to a product on appimagehub.com, a store where people other than the project may upload files. It is not the AppImage catalog at appimage.github.io, even though the names are alike.

When an AppImage includes update information, gAudit reports which format it uses, and the detail page for an outdated AppImage shows the embedded string verbatim. gAudit never runs updates itself and never contacts GitHub or appimagehub.com over the network. When update information is missing altogether, no updater tool knows where to look for fixes. That is why the report warns you.
