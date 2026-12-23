Part of [[Shared Folders|Shared-Folders]].

## The problem

Most desktops keep one folder for what you mean to share with others on the local network. In English it is `~/Public`. GNOME Sharing shares it, and so do many other sharing services by default. Keeping everything meant for others in that one folder means you can see at a glance what others may reach.

The name of the folder follows the language you had when you first logged in, and it is not renamed when you change language later. A home folder can therefore hold `Public`, `Offentlig`, `Öffentlich` and an older name a translation once used, side by side. Only one of them is the folder for sharing; the others are just folders. When several look like it, it is easy to put something in the wrong one, or to forget one that a service will share once it is switched on.

## What you can do

Look at the folders the report lists under *Folders That Look Like It*:

- A folder left over from a change of language can be merged into the folder in use. The page first checks, without changing anything, whether everything in it can be moved. Only if nothing stands in the way does it move the contents, and then it removes the empty folder. Nothing already in the folder in use is replaced, and no file is deleted.
- If a name is already in the folder in use, the page stops and names it, so you can decide which to keep.
- If a sharing service shares the folder, or a folder above it, the page moves nothing. Moving the contents away would change what is shared without you noticing.
- A link, or a folder on another disk, gets an explanation and no button.

If you use one of the other folders on purpose, keep it. The report only recommends; it never assumes a folder is a mistake.

Which folder is the folder for sharing is set in your user folder settings, `~/.config/user-dirs.dirs`, on the line `XDG_PUBLICSHARE_DIR`. Changing it there changes it for every program that follows the setting.

## How gAudit evaluates this

gAudit reads the folder for sharing from your user folder settings. It knows the names the folder can have from a table of every name the program that makes these folders (xdg-user-dirs) has given it, in every language through its history, together with the translations installed on this computer.

- The folder for sharing is shown as it is set: there, missing, or switched off in the settings.
- Each other folder with such a name is a [[recommendation|Glossary#recommendation]], and the row says how many items it holds.

A name alone proves nothing, since anyone can make a folder called `Public` by hand. That is why the report says such a folder is *probably* left over. A folder on another disk than your home folder is never looked in, since listing it could fetch it over the network; the row says it was not looked in.
