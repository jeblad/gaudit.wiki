Part of [[AppImage]].

## The problem

An **AppImage** (a standalone application file) that was built a long time ago—and has nothing updating it—has missed every security and bug fix released since. This page covers AppImages built six months ago or more: both those gAudit flags as overdue for an update and those that appear abandoned.

## What you can do

First, check whether the application is available in a format your system keeps up to date automatically. A **package** from your distribution or from the developer's own **software source**, or a **Flatpak** or **snap**, is usually better because your system updates it alongside everything else. If one is available, switch to that instead of the AppImage.

The detail page for each AppImage in gAudit's report helps you check. It provides a link to the application's home page when the file includes one, and a link to its update location (such as a GitHub releases page) if specified. gAudit makes no network requests on its own—links open in your browser only when you click them. When the file contains no address at all, the page offers two browser searches instead: one in the AppImage catalog and one on the web. gAudit cannot verify which search result is the official project, so you need to judge that yourself.

If no automatically updated package exists, download the latest AppImage from the project's official site and use it instead of the old file. Because the new copy will also age in the same way, downloading a new file is a temporary catch-up rather than a permanent fix.

If the file includes **update information**, its page displays that text exactly as stored in the file along with the command for **AppImageUpdate** (a tool from the AppImage project that reads it). To use it, you download AppImageUpdate from the project's releases page and make it executable. According to its documentation, AppImageUpdate saves the new version beside the old one without deleting the old file, and verifies that the download is intact—though it does not verify who built it, so use it only for applications you trust. gAudit never runs AppImageUpdate for you: it knows nothing about the target application, and without a verified signature, running updates is your own responsibility.

gAudit never removes files and never tells you to delete anything.

## Why rows are graded this way

gAudit reads when an AppImage was built from the timestamp of the root folder inside the file. It ignores the file's timestamp on disk, because copying or downloading changes that.

- **Under six months:** the report simply lists the age as information.
- **Six months or older:** gAudit shows a **recommendation** to update, since many projects release updates roughly every six months and a newer version may be out.
- **One year or older:** gAudit shows a **warning** that the application may be abandoned, since two release cycles have passed with nothing newer found.

gAudit only knows the age of your local file, not the state of the upstream project. Without checking over the network, an abandoned project looks identical to an outdated local copy of an active project—and the report notes both possibilities. That is why the row says nothing newer is known here, rather than claiming no newer version exists.
