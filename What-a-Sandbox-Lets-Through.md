## The problem

A [[sandbox|Glossary#sandbox]] confines an application within a security boundary so that if a flaw in the app is exploited, it can reach only what that boundary allows. The permissions granted to the app determine how wide that boundary is: an app allowed to read your entire home folder, talk freely to everything on your desktop, or access every hardware device has very little boundary left. This page explains how gAudit evaluates what each **Flatpak** app or **snap** can reach, and how you can remove permissions an app does not need.

## What you can do

Remove one permission at a time, then test the app after each change. If you remove something the app genuinely needs, part of it will stop working. You can then restore that permission using the command shown on the page. gAudit never alters app permissions itself.

**Flatpak apps.** An app's detail page lists each permission alongside a command to remove it, such as `flatpak override --user --nofilesystem=home`. For an app that only needs to read your files without changing them, the page also provides the command to restrict it to read-only access. Running `flatpak override --user --reset` followed by the app ID resets all of your overrides for that app back to its defaults, including any you added earlier. (Flatseal is a graphical app that manages the same permissions.)

**Snaps.** A snap's detail page lists each connected [[interface|Glossary#interface]] (permission connection) with `sudo snap disconnect <snap>:<plug>` to copy and run. This asks for your administrator password. Disconnecting only removes access. Reconnecting an interface is done with `sudo snap connect` using the same names, which the page shows for you.

## How permissions are graded

gAudit reports **who can reach what**. It never tries to guess how likely an attack is, and it does not judge how well an app is built. Every permission is evaluated by what an attacker who took over that app could do with it, not by whether you trust the app today.

For **Flatpak**, permissions ship with the app, and [[overrides|Glossary#override]] (set by you or another tool) add or remove access. gAudit evaluates them in Flatpak's own order: system-wide overrides first, then your user overrides, and finally the app's own defaults.

- **A way out of the sandbox:** permissions to talk to the whole session or system bus, or to ask Flatpak to launch programs outside the sandbox, allow an app to escape its boundary and are always a **warning**.
- **Wide access:** access to your entire home folder or the whole computer, access to all devices, or using [[X11|Glossary#x11]] without **Wayland**. (X11 is the older display system, which allows an app to read keystrokes typed into other windows; Wayland, the newer display system, blocks that.) Wide access is a **warning** when Flathub has not [[verified|Glossary#verified]] the app's publisher (see [[Who Published the App|Flatpak-Who-Published-the-App]]), and a **recommendation** (a note rather than a warning) when it has. For file permissions, the report notes whether an app can only read files or also change them. An app that can write anywhere in your home folder can alter startup files and run code outside the sandbox when you log in.

For **snaps**, a *classic* snap has no sandbox at all, and a snap in *developer mode* only logs boundary violations, so both count as having a way out of the sandbox. The same applies to interfaces that control `snapd`, containers, or kernel modules. Wide access covers your home folder, removable drives, keys, camera, microphone and network controls. It is a **warning** when the Snap Store has not verified the publisher, and a **recommendation** when it has.
