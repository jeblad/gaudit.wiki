Part of [[Flatpak]].

## The problem

It is not always obvious who created a **Flatpak** app, or whether the package you installed was built directly by its original developer. **Flathub** (the main app store for Flatpak) can mark a publisher as [[verified|Glossary#verified]]. This page explains the two facts gAudit reports about a Flatpak app's origin: whether Flathub has verified its publisher, and whether the app downloaded its main software directly from a vendor during installation. Neither fact is a security verdict on its own; both help you decide how much access to allow the app.

## What you can do

Open the app's detail page in gAudit's Flatpak report and follow the link to its Flathub page (shown whenever the app came from Flathub's official store). Check who publishes and maintains it there. If the publisher is unverified and the app requests wide permissions, trim away any permissions it does not need, as explained in [[What a Sandbox Lets Through|What-a-Sandbox-Lets-Through]].

When an app downloads its software directly from a vendor's website, the detail page shows that source address. In that case, you are trusting the vendor's website too, since Flathub did not build what was downloaded.

## Why it matters

Flathub can mark a publisher as **verified**. According to Flathub, that means the app is published by the original developer or an authorized party. It does not mean the app is safe. Nor does it guarantee that the original developer builds the package, since a verified app can still be maintained by community volunteers.

gAudit reads this status from the store metadata already cached on your computer. If that metadata is missing, gAudit reports the status as *not known* rather than *not verified*. Verification never creates a finding by itself; it only determines how wide permissions are graded: a **warning** when the publisher is not verified, and a **recommendation** (a note rather than a warning) when it is.

The second fact is [[extra data|Glossary#extra-data]]: the app's actual software was downloaded from the vendor's site when you installed it, instead of being built by Flathub. Zoom is an example. Flatpak checks that download against a [[checksum|Glossary#checksum]] (a file fingerprint) listed with the app. A matching checksum shows only that the file is the one that was listed, not who made it. Flathub did not build the program.
