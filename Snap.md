## What Snap checks

The **Snap** check in gAudit inspects the **snaps** (applications packaged with Canonical's Snap system) installed on your computer. gAudit reads local information directly from `snapd`, makes no network requests, and changes nothing on its own.

## The problem it addresses

Like any program, a snap can contain security flaws, and a flaw in an app you use is a potential entry point for an attacker. Snaps limit the damage by running inside a [[sandbox|Glossary#sandbox]], a boundary that isolates the snap from the rest of your computer. How well that boundary protects you depends on what the snap has been allowed to access, and whether it still receives updates. gAudit shows what each snap can reach and whether updates are flowing; it does not judge how well a snap is built.

## How Snap works

**snapd** is the background service that installs snaps and keeps them up to date. It downloads snaps from the **Snap Store** and updates them automatically in a process Snap calls **refreshing**.

A snap's level of isolation is controlled by its **confinement**:

- **Strict**: the snap is kept inside its sandbox.
- **Classic**: the snap has no sandbox at all and runs with the same access as a traditional system program.
- **Developer mode** (`devmode`): sandbox violations are logged rather than blocked.

What a strict snap is allowed to reach outside its sandbox is decided by its [[interfaces|Glossary#interface]], such as access to your home folder, a camera, or network settings. `snapd` connects them for it.

Every snap also runs on top of a **base** (a minimal shared system layer), and some snaps are **content snaps** whose only job is to supply shared files to other snaps.

## What the report covers

Each section in the report links to a page explaining that kind of finding:

- [[Automatic Updates|Automatic-Updates]]: whether `snapd` is keeping your snaps refreshed;
- [[What a Sandbox Lets Through|What-a-Sandbox-Lets-Through]]: what files, devices, and settings each snap can reach;
- [[Software That Lost Its Source of Updates|Software-That-Lost-Its-Source-of-Updates]]: snaps installed from a local file or held back from updates;
- [[Left Behind|Left-Behind]]: unused bases and content snaps that no installed snap needs;
- [[Software That Is Missing|Software-That-Is-Missing]]: shown when the check cannot run because a required library is missing.

Flatpak apps are checked with similar questions under [[Flatpak]].
