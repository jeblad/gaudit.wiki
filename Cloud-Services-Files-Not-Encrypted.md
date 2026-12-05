Part of [[Cloud Services|Cloud-Services]].

## The problem

When you set up encryption with **rclone**, the encrypted files are stored inside a single folder at the cloud service, named `Encrypted`. Some files sit outside that `Encrypted` folder, where the cloud provider can read them. These are files that were already in your cloud account beforehand, or that were uploaded later through the service's website, official app, or another computer. If only your **private disk** (the folder showing your encrypted files) is mounted on your computer, you will not even see those unencrypted files locally. This page explains how gAudit checks for them and what you can do if any are found.

## What you can do

gAudit checks only when you ask it to. Checking requires contacting the cloud service over the network, so it never runs automatically when the report opens, and never on **Home**. Until you press the check button on the page, the row says *not looked for*. When you press it, gAudit runs `rclone lsf` using rclone's own login, lists the top level of the cloud account excluding `Encrypted`, and counts what is there. Only the count comes back; no file names are stored or shown.

If gAudit finds files outside the encrypted folder, you have three options:

- set up the **shareable disk** (a second mounted folder showing the account as it is) so those files become visible on your computer;
- leave them outside if you are sharing them intentionally; or
- move anything that should stay private into your private disk.

gAudit never moves files itself, so you move them in your file manager. Note that a cloud provider may keep an older unencrypted copy for a while after a file is moved.

## Why a row is judged this way

Files outside the `Encrypted` folder raise a **warning** because the provider can read them, and that warning appears on Home as well. When everything is inside `Encrypted`, the row is marked fine. The result is *unknown* if the service fails to answer, and unencrypted files cannot be distinguished when encryption wraps the entire cloud account rather than a subfolder.

Only the top level of the account is checked; files nested deeper inside an unencrypted folder count under that folder. This row is hidden when the shareable disk is already mounted, because those unencrypted files are already visible to you.
