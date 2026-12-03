## The problem

A **sandbox** keeps a program inside a boundary, so a flaw in it reaches only what the boundary lets through. The permissions the program has been given decide how wide that boundary is. An app that may read your whole home folder, talk to everything else on the desktop or use every device has little boundary left. This page is about what each app or snap may reach, and about taking away the reach it does not need.

## What you can do

Take away one permission at a time, and try the app after each. A permission that the app needs will make something stop working, and then you put it back with the command shown for it. The program never changes a permission itself.

**Flatpak apps.** An app's page lists each permission, with the command that takes it away, for example `flatpak override --user --nofilesystem=home`. For an app that only needs to read your files, the page also gives the command that keeps it to reading. `flatpak override --user --reset` followed by the app's name puts all your overrides for that app back to the default, including any you set earlier. Flatseal is a graphical program that does the same job.

**Snaps.** A snap's page lists each connection, with `sudo snap disconnect <snap>:<plug>` to copy. It asks for your administrator password. Disconnecting only takes access away. Connecting again is your own command, `sudo snap connect` with the same names, and the page shows it.

## Why it is graded as it is

The program says who can reach what, never how likely an attack is, and never how well an app is made. A permission is judged by what an attacker who took over the app could do with it, not by whether you trust the app today.

For Flatpak, an app's permissions come with the app, and **overrides**, which you or a tool set, add to them or take some away. They are read in Flatpak's order: the system's first, then yours, then the app's own. An app that may reach the whole session or system bus, or ask Flatpak to start programs outside the sandbox, has a way out of it, and that is always a warning. Wide access means your whole home folder or the whole computer, every device, or X11 without Wayland. X11 is the older way programs draw on the screen, and it lets an app see the keys you type in other windows, while Wayland, the newer way, does not. Wide access is a warning when Flathub has not verified who publishes the app, which [[Who Published the App|Flatpak-Who-Published-the-App]] explains, and a recommendation when it has. For files, the report says whether the app may only read or also change them, since an app that can change every file can also change the ones that start programs when you log in.

For snaps, a *classic* snap has no sandbox and a snap in *developer mode* only logs violations, so both count as a way out. So do interfaces that control snapd, containers or kernel modules. Wide access, such as your home folder, removable media, keys, camera, microphone or network settings, is a warning when the store has not verified the publisher, and a recommendation when it has.
