## What Flatpak is here

This check looks at the apps on your computer that were installed with Flatpak, the system for installing and running apps in a sandbox. It reads what is on the computer and asks nobody over the network, and it changes nothing by itself.

## The problem it is meant to solve

An app can have flaws, and a flaw in an app you use is a way in for whoever finds it. Flatpak limits the damage by running each app in a **sandbox**, a boundary that keeps the app away from the rest of your computer. That protection depends on two things: how much the app has been allowed to reach, and whether the app keeps getting fixes. The check tells you who can reach what, and whether the fixes still arrive. It does not judge how well an app is made.

## The systems it uses

**Flatpak** installs apps from a **remote**, a store of apps. The biggest one is **Flathub**. An app can be installed for you only, or for all users of the computer, and the report keeps the two apart.

An app does not carry everything it needs. It stands on a **runtime**, a shared set of libraries, and the runtime has an **end of life** when its developers stop fixing it. Every app on it then goes without security updates.

Each app has **permissions**: which of your files it may open, which devices it may use, and which other programs it may talk to. They come with the app, and an **override**, set by you or a tool, can add to them or take some away.

Flathub can also mark a publisher as **verified**.

## What the report covers

Each group leads to a page about one kind of problem:

- [[Automatic Updates|Automatic-Updates]]: whether something keeps the apps updated;
- [[What a Sandbox Lets Through|What-a-Sandbox-Lets-Through]]: what each app may reach;
- [[Software That Lost Its Source of Updates|Software-That-Lost-Its-Source-of-Updates]]: apps and runtimes that no longer get updates;
- [[Left Behind|Left-Behind]]: parts that no installed app needs;
- [[Who Published the App|Flatpak-Who-Published-the-App]]: what Flathub says of the publisher, and apps whose program comes from the vendor;
- [[Software That Is Missing|Software-That-Is-Missing]]: when the check cannot run for lack of a library.

Snap apps get the same questions in [[Snap]].
