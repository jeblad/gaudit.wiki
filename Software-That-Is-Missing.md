## The problem

The program reads Flatpak and snapd with small helper programs of its own, kept apart so only they depend on the libraries involved. When such a library is not installed, the check cannot run, and the report says so in a group of its own instead of showing nothing. Nothing is wrong with your apps. The program just cannot see them yet. This page is about installing the missing library.

## What you can do

Open the row. The page shows the package name and the command that installs it from your distribution's own software sources, to copy and run in a terminal. Installing asks for your administrator password. Then run the check again.

The library for Flatpak is `libflatpak0`, and for snaps it is the JSON library `json-glib`. Installing a library from your distribution's own sources is an ordinary and reversible thing to do.

## Why it can be missing

The Flatpak package does not depend on `libflatpak0`, so the library really can be missing even when Flatpak itself works. The same goes for snaps and `json-glib`.
