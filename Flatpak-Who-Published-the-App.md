## The problem

You often cannot tell who made an app, or whether the package you got is the one the developer made. Flathub is the main store for Flatpak apps, and it can mark a publisher as verified. This page is about the two facts the program can show: whether Flathub has verified the publisher, and whether the app downloaded its program from the vendor when it was installed. Neither is a verdict on its own. They help you decide how much reach to allow an app.

## What you can do

Open the app's page in the report and follow the link to its page on Flathub, which is shown when the app came from Flathub's own remote. Read what the publisher says about it there. If the publisher is not verified and the app has wide permissions, take away what it does not need, as on [[What a Sandbox Lets Through|What-a-Sandbox-Lets-Through]].

For an app that downloaded its program from the vendor, the page says where from. Such an app is only as trustworthy as that vendor's site, since Flathub did not build what was downloaded.

## Why it matters

Flathub can mark a publisher as **verified**. In Flathub's own words, that means the app is published by the original developer or an authorized party. It does not mean the developer builds the package, and it does not mean the app is safe. An app can be verified and still be community maintained.

The program reads this from the store's description kept on your computer. When that is missing, the answer is *not known*, never *not verified*. A missing mark decides only how a wide permission is graded: a warning when the publisher is not verified, and a recommendation when it is.

The other fact is **extra data**: the app's program was downloaded from the vendor's own site when you installed it, instead of being built by Flathub. Zoom is an example. Flatpak checks what was downloaded by a checksum, but Flathub did not build it.
