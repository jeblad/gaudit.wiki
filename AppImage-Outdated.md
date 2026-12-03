Part of [[AppImage]].

## The problem

An AppImage that was built a long time ago, and that nothing updates, has missed the fixes made since. This page is about AppImages built six months ago or more, and about what you can do for them. It covers the ones the report calls overdue for an update and the ones that seem abandoned.

## What you can do

Start by looking for the same program in a form the system keeps updated. A package from your distribution, from the program's own software source, a Flatpak or a snap are all good, since the system then updates the program together with everything else. If you find one, use it in place of the AppImage.

The page for each AppImage helps you look. It shows a link to the program's home page when the file names one, and a link to the place its updates come from when the file says so, for example the releases of a project on GitHub. The program makes no request itself. The links open in your browser when you click them. When the file names no place at all, the page offers two searches in your browser instead, one in the AppImage catalogue and one on the web. The program cannot tell which result is the project's, so that is for you to judge.

If there is no such form, download the newest AppImage from the program's own site and use it in place of the old one. The new file will grow old in the same way, so this is a way to catch up, not a lasting fix.

If the file has update information, the page for it shows that information exactly as the file writes it, and the command for a tool that can use it. The tool is AppImageUpdate, from the AppImage project. You download it from the project's releases page and make it executable. The project's documentation says it saves the new version beside the old one and leaves the old one untouched. It checks that what it downloads is intact. It does not check who made it, so use it only for a program you trust. The program never runs the tool. It knows nothing about the program, and there is no signature to check who made the update, so running it is your own responsibility.

The program removes nothing, and it does not tell you to remove anything.

## Why it is graded as it is

The check reads when the AppImage was built, from the date of its root folder inside the file. The date of the file itself is not used, because copying and downloading change it.

Under six months, the report only states the age. From six months, it recommends updating. The programs an AppImage is made from tend to release about every six months, so a new version should be out. From a year, it warns that the program seems abandoned: two such periods have passed with nothing new.

What the program knows is the age of your copy, not of the project. Without the network, an abandoned program cannot be told apart from an old copy of a program that is still maintained, and the report says both. That is why the row says that nothing newer is known here, and does not say that none exists.
