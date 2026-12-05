## The problem

gAudit inspects **Flatpak** and **snapd** through small helper tools of its own, kept separate so that only those helpers depend on the extra system libraries involved. When one of those libraries is missing on your computer, that check cannot run. gAudit then displays a message in its own group instead of silently skipping the check. Nothing is wrong with your apps; gAudit simply cannot inspect them yet. This page explains how to install the missing library.

## What you can do

Open the row in gAudit. The page displays the package name and the command to install it from your distribution's own **software sources**, ready to copy and run in a terminal. Installing a system package requires your administrator password. Once it is installed, run the check again.

The required library is `libflatpak0` for Flatpak, and the JSON library `json-glib` for snaps. The library comes from your distribution's own software sources, so your system keeps it updated with everything else.

## Why it can be missing

On some systems, the `flatpak` package does not depend on `libflatpak0`, so the library can genuinely be absent even when Flatpak apps work fine. The same applies to `snapd` and `json-glib`.
