## The problem

Software stays secure through a steady flow of fixes from whoever maintains it. When that link is broken, the program keeps running, yet any security flaws remain unpatched. The exact cause varies, and gAudit's report states which one applies. In every case the path to updates is cut off. This page explains those cases for **Flatpak** and **Snap** and what you can do about them.

## What you can do

gAudit never makes network requests for these checks, so it reports only what can be seen on your computer. The right step depends on the case:

- **A Flatpak app that has reached its end of life, or is no longer offered**: [[End of life|Glossary#end-of-life]] means its maintainers have stopped issuing fixes; *no longer offered* means the store (**remote**) you installed it from has removed it. The app still works, but no security updates will arrive. Look for an alternative from an active source, and remove the old app once you have replaced it. The app's detail page explains this; removing it is your choice.
- **A Flatpak runtime installed from a remote that no longer carries it**: A [[runtime|Glossary#runtime]] is the shared set of libraries an app depends on, and a **remote** is an app store such as Flathub. If another remote you already have configured offers that exact runtime, the detail page provides the command to switch it over: `flatpak install --reinstall` with the remote and runtime name.
- **An unused runtime at its end of life**: `flatpak uninstall --unused` removes unused runtimes. If Flatpak was told to keep a runtime (this is called *pinning* it), that command leaves it alone, so the page provides a separate command to remove it. See [[Left Behind|Left-Behind]] for more on removing leftover parts.
- **A snap installed from a local file**: A snap installed manually from a `.snap` file is never refreshed automatically and was not [[verified|Glossary#verified]] by the Snap Store. Running `sudo snap refresh --amend` switches it to track the store instead. gAudit counts locally installed snaps as a **warning**.
- **A snap held back from updates**: `sudo snap refresh --unhold` lifts the update hold. An indefinite hold raises a **warning**, whereas a temporary hold is only a **recommendation** (a note rather than a warning), since you may have paused updates briefly on purpose.

## Why gAudit checks this offline

A Flatpak app or runtime can lose updates in three ways: its runtime reaches **end of life** (leaving every app on it without security fixes), the remote drops the app (which gAudit detects from the store list Flatpak cached the last time it checked for updates), or a runtime points to a remote that no longer provides it. gAudit reads those cached lists locally and never queries a remote over the network, because doing so would tell the remote which apps you have installed.

Regular distribution packages that no software source offers have the same root cause in a different system; see [[Updates]] and [[Packages Without a Source|Updates-Packages-Without-a-Source]].
