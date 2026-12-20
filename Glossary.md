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

A secret file that proves who you are, for example when you log in to another computer with SSH. Anyone who gets a copy of the key can do the same.

<!-- translators: Never "certificate": in SSH a certificate is something else, a key signed by an authority. -->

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

## Words about cloud services

<!-- term: synced-folder -->
### Synced folder

A folder on this computer that a cloud service keeps a copy of. What you put there is sent to the service, now or later, and what changes at the service comes back.

<!-- term: mounted-folder -->
### Mounted folder

A folder that shows what is at a cloud service, fetching each file when it is used. Nothing is kept on the computer but what is in use. When nothing is mounted, the folder is empty.

<!-- term: private-disk -->
### Private disk

A mounted folder whose files are encrypted on this computer before they are sent, so the cloud service cannot read them. Its name ends in "(private)".

<!-- term: shareable-disk -->
### Shareable disk

A mounted folder that shows the account at the cloud service as it is, which the service can read, and which can be shared with others. Its name ends in "(shared)".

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
