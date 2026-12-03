Part of [[AppImage]].

## The problem

When you download a newer version of an AppImage, the old file often stays where it was. Both are then on the computer, and it is easy to start the old one by mistake, for example from a shortcut, a menu entry or the downloads folder. This page is about older copies of a program when a newer copy is on the computer too, and about what you can do with them.

## What you can do

Use the newer copy. If a shortcut or a menu entry still starts the old one, change it so that it starts the new one.

The program removes nothing and does not tell you to. Whether to keep the old copy is your choice.

## Why they are found

The program compares file names after it leaves out what changes from one copy to the next: versions, the architecture, and git hashes. Two files that have the same name left are taken as copies of the same program, and the one built earlier, by at least a day, is the older copy. The date is read from inside the file, as for [[Old AppImages|AppImage-Outdated]].

This is a guess from the names. Two different programs can have names that look alike, and one program can be named differently in two places. That is why the row says that a file looks like an older copy.

An older copy is always a recommendation, whatever its age, since the newer copy is already on the computer. The newer copy is judged by its own age. Two files built on the same day are not older copies of each other.
