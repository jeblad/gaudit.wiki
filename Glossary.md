The words gAudit uses, and what each one means. The program, this help, and every translation use these words in the same sense, so one word always means one thing. If a word in gAudit is hard to follow, look here first, and if it is not here, please [open an issue](https://github.com/jeblad/gaudit/issues) or add it.

<!-- translators: This page is the reference for every translation of gAudit, both the program's texts and the help. Translate each entry's heading and text, and keep every "term:" comment exactly as it is: the key ties an entry to the same entry in every language. Notes like this one are for translators and are never shown to users. A translation of this page is reviewed by people who speak the language; where the right word depends on culture, or on the words a group of people use among themselves, ask for help instead of choosing. -->

## The program

<!-- term: sidebar -->
### Sidebar

The list at the side of the window: Home, and one entry for each check. Picking an entry opens that check's page. You can hide the sidebar with the button at the top of the window.

<!-- translators: Norwegian: "sidepanel". -->

<!-- term: header-bar -->
### Header bar

The bar along the top of the window, with the page's title, Back and Forward, the report level, Reload, and the switch for administrator rights.

<!-- translators: Norwegian: "tittellinje". -->

<!-- term: back-forward -->
### Back and Forward

The two buttons at the start of the header bar. gAudit remembers the pages you have gone to, as a web browser does, and Back and Forward walk through them. A button is gray when there is no page that way, or when the page would no longer show what is true now.

<!-- term: report -->
### Report

What a check found, on its own page. A report is made of **groups**, each answering one question, and each group of **rows**, one for each thing found. Home shows one row for each group of each report.

<!-- term: report-level -->
### Report level

How thoroughly the checks look: **Quick**, **Normal** or **Thorough**. Quick is fast and runs every time gAudit opens. Higher levels look further and take longer, and some need administrator rights. A higher level never shows fewer rows than a lower one.

<!-- translators: Norwegian: "Rask", "Vanlig", "Grundig". Never a word that makes a level sound unreasonable to choose, such as "paranoid". -->

<!-- term: administrator-rights -->
### Administrator rights

What gAudit needs to read some parts of the computer, or to change something for the whole computer. You give them with your password, and only after you press the switch in the header bar: gAudit never asks for your password on its own. The rights end by themselves a little while after the last check that needed them.

## What a row says

<!-- term: ok -->
### Check mark

Nothing wrong was found. It means no signs of trouble were seen, not that the computer is proven safe.

<!-- term: warning -->
### Warning

Something that should be put right. The row leads to a page that says how.

<!-- term: recommendation -->
### Recommendation

Something that may be better done another way, but may also be as it is on purpose. A recommendation never counts as a problem. Its page explains, and says to keep things as they are when they are so on purpose.

<!-- term: unknown -->
### Unknown

gAudit could not find out. It never guesses: what it cannot tell is said as unknown.

<!-- term: not-supported -->
### Not supported on this system yet

gAudit cannot check this on this kind of system. That is not the same as unknown: it was not tried, because gAudit does not know how here.

## Words about the computer

<!-- term: plugged-in -->
### Plugged in

A disk or USB stick put into the computer.

<!-- translators: Use the everyday words people without a technical background use. Norwegian: "satt inn". Avoid forms of "plugge inn" that can be read as installing an add-on (a plugin), or as something electrical. -->

<!-- term: key -->
### Key

A cryptographic key (a private and public key pair, or a signing key) used to prove who you are—such as when logging in over SSH—or to check software signatures. Anyone who gets your private key can act as you.

<!-- translators: Never "certificate": in SSH a certificate is something else, a key signed by an authority. -->

<!-- term: key-file -->
### Key file

A file on the computer that holds a private key, such as an SSH private key file or `.pem` file. Anyone who can read the file can copy it and use the key, unlike a hardware security key.

<!-- translators: Norwegian: "nøkkelfil". -->

<!-- term: security-key -->
### Security key

A small device, often plugged into a USB port, that holds a key which cannot be copied out of it. It usually asks for a PIN or your fingerprint before it is used.

<!-- term: software-source -->
### Software source

A place the computer fetches programs and their updates from, signed so the computer can check where they came from. A program that has no software source gets no updates.

<!-- term: runtime -->
### Runtime

A set of shared parts that a Flatpak app runs on top of, so each app need not bring them itself. It gets its updates on its own, and an app is only as up to date as the runtime under it.

<!-- translators: Translate it, never keep the English word. Norwegian: "kjøretidsmiljø" (et kjøretidsmiljø, flere kjøretidsmiljøer), never "kjøretid", which is how long something runs. Where the engine that runs a program is meant, and not the parts around it, the Norwegian word is "kjøretidssystem"; gAudit has no such text so far. -->

<!-- term: root -->
### Root

The administrator account on Linux, with access to read and change everything on the computer. When gAudit says something is kept by root, regular user accounts cannot alter it.

<!-- term: secret -->
### Secret

A file holding a private key (a key file), password database, or saved login, such as an SSH key file, a KeePass database, or a `.netrc` file. In gAudit, a secret means these files specifically, not ordinary private documents.

<!-- term: locked -->
### Locked

A background service masked in the system so neither Settings nor another program can start it until you unlock it again. In gAudit, locking a service is different from locking your screen or setting a password.

<!-- translators: Norwegian: "låst" (for a masked service), not "skjermlås". -->

<!-- term: package -->
### Package

A program and its files bundled together for your system's package manager to install, update, and remove cleanly.

<!-- term: package-manager -->
### Package manager

The system tool that fetches, verifies, installs, and updates packages from software sources, such as `apt` on Debian and Ubuntu, `dnf` on Fedora, or `pacman` on Arch.

<!-- term: mirror -->
### Mirror

A server, often hosted locally in your country, that holds a copy of a distribution's software archive. A mirror is fine for ordinary updates, but one that lags behind can delay security updates.

<!-- translators: Norwegian: "speil". -->

<!-- term: signature -->
### Signature

A cryptographic mark a developer or software source puts on a file using a secret key. Checking it proves who published the file and that nothing changed since it was signed.

<!-- term: checksum -->
### Checksum

A short fingerprint calculated from a file's contents. A matching checksum proves the file is intact and matches what was listed, not who made it: anyone who can replace a file on an untrusted site can replace its checksum too.

<!-- translators: Norwegian: "sjekksum". -->

<!-- term: fingerprint -->
### Fingerprint

A short code that uniquely identifies a cryptographic signing key, used to verify that a key belongs to the developer or organization you expect.

<!-- translators: Norwegian: "fingeravtrykk". -->

<!-- term: sandbox -->
### Sandbox

A boundary around an app that restricts which files, devices, and system services it can reach if the app has a flaw or is taken over. A sandbox protects you only as far as its permissions stay narrow.

<!-- translators: Norwegian: "sandkasse". Keep distinct from "playpen" ("lekegrind"), which is for gAudit's own rule engine. -->

<!-- term: interface -->
### Interface

In Snap, a permission connection between a snap and part of the computer—such as your home folder, camera, or network settings—not a graphical user interface.

<!-- translators: Norwegian: "grensesnitt". -->

<!-- term: verified -->
### Verified

On Flathub or the Snap Store, a mark saying the app is published by its original developer or an authorized party. It does not mean the app is safe, audited, or built without community maintainers.

<!-- term: extra-data -->
### Extra data

A Flatpak app whose actual program is downloaded directly from the vendor's website during installation, instead of being built by Flathub.

<!-- term: override -->
### Override

A setting you or a tool added on top of a Flatpak app's defaults to grant extra access or take permissions away.

<!-- term: end-of-life -->
### End of life

When maintainers stop releasing updates and security fixes for a runtime, app, or distribution release, leaving known flaws unpatched.

<!-- term: tunnel -->
### Tunnel

A running program or service that forwards connections from the internet straight to a service on this computer, bypassing your router and its firewall.

<!-- term: x11 -->
### X11

The older Linux display system, where an app can see keystrokes typed into other windows. The newer display system, **Wayland**, blocks apps from reading input meant for other windows.

## Words about cloud services

<!-- term: synced-folder -->
### Synced folder

A folder on this computer that a cloud service keeps a copy of. What you put there is sent to the service, now or later, and what changes at the service comes back.

<!-- term: mounted-folder -->
### Mounted folder

A folder that shows what is at a cloud service, fetching each file when it is used. Nothing is kept on the computer but what is in use. When nothing is mounted, the folder is empty.

<!-- term: private-disk -->
### Private disk

Cloud storage mounted as a folder whose files are encrypted on this computer before they are sent, so the cloud service cannot read them. Called a disk to keep it apart from folders at the service; its name ends in "(private)".

<!-- term: shareable-disk -->
### Shareable disk

Cloud storage mounted as a folder that shows the account at the cloud service as it is, which the service can read, and which can be shared with others. Called a disk to keep it apart from folders at the service; its name ends in "(shared)".

<!-- translators: Never "shared folder": a cloud service's own shared folders are another thing, and mixing them up is how private files get published. Norwegian: "delt" in the folder's name. -->

<!-- term: display-name -->
### Display name

The name gAudit shows for a folder: a name you give it, or else the folder's own name, which is also what the file manager shows.

## Words about how gAudit works

<!-- term: help -->
### Help

These pages, read inside gAudit as well as on the web. gAudit keeps a copy of them that matches its version, so they can be read when the network is not there.

<!-- term: playpen -->
### Playpen

The confined place where gAudit's rules run: a rule gets the facts and gives back a report, and cannot read files, use the network or start programs. It is called a playpen, not a sandbox, because it keeps a rule in, without anyone claiming there is no gap between the bars.

<!-- translators: Norwegian: "lekegrind". -->
