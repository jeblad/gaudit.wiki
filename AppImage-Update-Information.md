Part of [[AppImage]].

## The problem

An AppImage without update information cannot be updated by a tool. Someone has to find a newer version by hand, and nothing reminds you to do it. This page is about AppImages that have no update information, and about what you can do for them. The report calls this a warning.

## What you can do

Look for a newer version yourself. A package from your distribution or from the program's own software source, or a Flatpak or a snap, is best, since the system then keeps the program updated for you. Otherwise, look on the program's own site and download the newest AppImage.

The page for the AppImage shows where to look, as links that open in your browser when you click them: the home page, and the place the updates come from if the file names one. An Electron program can name its own update source in a file inside the AppImage, and the page uses that too. If the file names nothing, the page offers two searches instead. The program cannot tell which result is the project's.

You can also ask the project to add update information to its AppImages. The tool that makes AppImages can embed it.

## Why it is a warning

The AppImage specification lets an image carry update information, a short text in a section of the file that tells a tool where to find newer versions. It defines three kinds. A `zsync` text points to a web address. A `gh-releases-zsync` text points to the releases of a project on GitHub. A `pling-v1-zsync` text points to a program on AppImageHub, the store that the specification names. An image can carry one of them.

Where a file has update information, the report says which kind it is, and the page for an old AppImage shows the text exactly as the file has it. The program never runs the update, and it does not ask GitHub or AppImageHub for newer versions. Update information that is missing means that no tool has anywhere to look, which is why the report says so.
