## What Flatpak checks

The **Flatpak** check in gAudit inspects apps installed through Flatpak, the system for installing and running Linux desktop applications inside an isolated boundary. gAudit reads only what is stored locally on your computer. It makes no network requests and changes nothing on its own.

## The problem it addresses

Any application can have security flaws, and a flaw in an app you use gives an attacker a potential way onto your computer. Flatpak limits the damage by running each app inside a [[sandbox|Glossary#sandbox]], a boundary that restricts what the app can touch on the rest of your system. How much protection that sandbox gives depends on two things: how wide the app's permissions are, and whether the app still receives updates. gAudit shows what each app can reach and whether fixes are still arriving. It does not judge how well an app is written.

## How Flatpak works

**Flatpak** installs apps from a **remote** (an app repository or store), the largest of which is **Flathub**. Apps can be installed either for your user account alone or system-wide for all users, and the report separates the two.

An app does not bundle everything it needs on its own. Instead, it runs on top of a [[runtime|Glossary#runtime]], a shared set of system libraries. A runtime reaches its [[end of life|Glossary#end-of-life]] when its maintainers stop releasing fixes for it, which leaves every app using that runtime without security updates.

Each app also declares **permissions**: which of your files it can read or modify, which devices it can access, and which system services it can talk to. Those defaults ship with the app, and an [[override|Glossary#override]] (set by you or a permissions tool) can grant extra access or take permissions away.

Flathub can also mark a publisher as [[verified|Glossary#verified]]. According to Flathub, this means the app is published by the original developer or an authorized party. gAudit reports the status as a fact, and it affects how wide permissions are graded. See [[Who Published the App|Flatpak-Who-Published-the-App]].

## What the report covers

Each section in the report links to a page explaining that kind of finding:

- [[Automatic Updates|Automatic-Updates]]: whether something keeps your Flatpak apps updated;
- [[What a Sandbox Lets Through|What-a-Sandbox-Lets-Through]]: what files, devices, and services each app can reach;
- [[Software That Lost Its Source of Updates|Software-That-Lost-Its-Source-of-Updates]]: apps and runtimes that no longer receive updates;
- [[Left Behind|Left-Behind]]: unused runtimes and support parts that no installed app needs;
- [[Who Published the App|Flatpak-Who-Published-the-App]]: what Flathub says about the publisher, and apps that download software directly from a vendor;
- [[Software That Is Missing|Software-That-Is-Missing]]: shown when the check cannot run because a required library is missing.

Snap apps are checked with similar questions under [[Snap]].
