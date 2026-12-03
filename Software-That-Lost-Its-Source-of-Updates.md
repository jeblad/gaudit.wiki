## The problem

Software stays safe through a steady stream of fixes from whoever maintains it. When that stream no longer reaches your computer, the software goes on working but its flaws stay. The reasons differ, and the report says which one applies. What they share is that the channel to the maintainer is cut. This page is about software in that state, and about what you can do for it.

## What you can do

The program never asks over the network, so it only knows what is on the computer. What fits depends on the case.

**A Flatpak app that has reached its end of life, or that is no longer offered.** End of life means that its developers have stopped fixing it, and no longer offered means that the store it was installed from has dropped it. It still works, but nobody fixes it any more. Look for a replacement from another source, and remove the old one when you have one. The page for an app says so, and removing it is your choice.

**A Flatpak runtime installed from a remote that no longer has it.** A runtime is what an app stands on, and a remote is a store of apps and runtimes. If another remote you have set up offers the same runtime, the page gives the command that moves it there, `flatpak install --reinstall` with the remote and the runtime's name.

**A runtime at its end of life that nothing uses.** `flatpak uninstall --unused` removes it. A runtime that Flatpak was told to keep, which is called pinned, is kept by that command, so the page gives a separate command for that part. See [[Left Behind|Left-Behind]] for removing parts.

**A snap installed from a file.** It was never refreshed and the store did not sign it. `sudo snap refresh --amend` makes it a store snap. The report counts it as a warning.

**A snap held back from updates.** `sudo snap refresh --unhold` ends the hold. A hold without an end is a warning, and a hold for now is only a recommendation, since you may have a reason.

## Why the program reads it this way

An app or runtime can be cut off in three ways. A runtime reaches its **end of life**, so every app on it goes without security updates. The remote an app was installed from can stop offering it, which the program reads from the list Flatpak kept at its last look for updates. Or a runtime was installed from a remote that does not have it any more, so Flatpak never finds an update. It never asks over the network, since that would also tell a remote which programs you have installed.

A package from the distribution that no software source offers is the same problem in another system, covered under [[Updates]].
