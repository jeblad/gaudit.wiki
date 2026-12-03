## What Snap is here

This check looks at the snaps installed on your computer, the apps that Canonical's Snap system installs and runs. It reads what snapd says about them and asks nobody over the network, and it changes nothing by itself.

## The problem it is meant to solve

A snap can have flaws, like any program, and a flaw in a snap you use is a way in for whoever finds it. Snaps limit the damage by running in a **sandbox**, a boundary that keeps the snap away from the rest of your computer. That protection depends on how much the snap has been allowed to reach, and on whether it keeps getting fixes. The check tells you who can reach what, and whether the fixes still arrive. It does not judge how well a snap is made.

## The systems it uses

**snapd** is the service that installs snaps and keeps them updated. It gets them from the **Snap Store**, and it **refreshes** them, which is what updating is called here, by itself.

A snap's reach is set by its **confinement**. A *strict* snap is kept inside its sandbox. A *classic* snap has no sandbox, and a snap in *developer mode* only logs where it breaks the rules. What a strict snap may still reach is decided by its **interfaces**, which snapd connects for it: your files, a camera, the network's settings and so on.

A snap stands on a **base**, a shared minimal system, and some snaps are **content snaps** that only supply files to others.

## What the report covers

Each group leads to a page about one kind of problem:

- [[Automatic Updates|Automatic-Updates]]: whether snapd keeps the snaps refreshed;
- [[What a Sandbox Lets Through|What-a-Sandbox-Lets-Through]]: what each snap may reach;
- [[Software That Lost Its Source of Updates|Software-That-Lost-Its-Source-of-Updates]]: snaps installed from a file or held back from updates;
- [[Left Behind|Left-Behind]]: parts that no installed snap needs;
- [[Software That Is Missing|Software-That-Is-Missing]]: when the check cannot run for lack of a library.

Flatpak apps get the same questions in [[Flatpak]].
