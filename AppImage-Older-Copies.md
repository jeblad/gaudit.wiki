Part of [[AppImage]].

## The problem

When you download a newer version of an **AppImage** (a standalone application file), the older file often stays sitting where it was. With both copies on your computer, it is easy to launch the old, unpatched version by mistake from a desktop shortcut, an application menu entry, or your Downloads folder. This page explains how gAudit detects older copies alongside newer ones and what you can do about them.

## What you can do

Use the newer copy. If a shortcut or menu entry still launches the older file, update it so that it points to the new version instead.

gAudit never removes files and never advises you to delete them. Whether to keep or remove the old copy is up to you.

## How older copies are detected

gAudit compares AppImage file names after stripping out the parts that change from one release to the next: version numbers, CPU architecture, and Git commit hashes. When two files share the same remaining base name, it treats them as copies of the same application, and any copy built at least one day earlier than the newest one is flagged as an older copy. Build dates are read from inside each file, as explained in [[Old AppImages|AppImage-Outdated]].

Because this match relies on file names, it is only a best guess: two unrelated applications can have similar names, and one application can be named differently across releases. That is why the report says a file *looks like* an older copy.

An older copy is always shown as a **recommendation** (rather than a **warning**) regardless of its age, since the newer version is already present on your computer. The newer copy is evaluated separately by its own age. Files built on the same day are not flagged as older copies of one another.
