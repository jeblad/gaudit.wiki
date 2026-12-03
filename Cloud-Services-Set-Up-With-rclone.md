Part of [[Cloud Services]].

## The problem

You want a cloud service you can reach from your computer, and you want what you put there to be encrypted before it leaves, so the provider cannot read it. This page is about setting that up with **rclone**. It is one way among several, since a service's own program, a program made by others, or what your desktop has built in can do much of the same, and the report finds those too. The program suggests rclone because its source code is open, your system keeps it up to date, it logs in from your computer only, and it can encrypt.

## What you can do

Open *Set Up With rclone* beside the report, and choose the service. The page takes you through it. It shows where you are, so a service that is half set up continues from there.

First, rclone must be installed. If it is not, the page shows `sudo apt install rclone` to copy, from your system's own sources, so it gets updates. For some services you need a one-time login token from the service's website, and the page opens the right page for you. Others, such as Dropbox, log in through the browser. Then you run `rclone config` in a terminal, and the page lists what rclone asks and what to answer, one row for each question. The program writes nothing to rclone's settings itself, and never sees a token.

Encryption is optional, and recommended. It is a second `rclone config` that adds an encrypted layer over a folder at the service, with passwords rclone makes for you. **Keep those passwords apart from this computer**: without them nobody can read the files, you included. The service still sees how large each file is, when it was changed, how many files there are, and that they are encrypted, so this gives privacy, not secrecy about that you use it.

Last, a mount command, which connects the service as a folder on your computer and which you copy and run. You can then also let the program write a small service file that mounts the folder at each login, after you press *Write the File*. It is shown in full before anything is written, and it is only written as a new file, never over another. A mount that you only start by hand ends when you log out, and the folder is then an empty one, where what you save stays on the computer, unencrypted.

With encryption, an account becomes two disks. The private disk, for example `Dropbox (private)`, holds what is encrypted before it leaves. The shareable disk, `Dropbox (shared folder)`, is the account as it is: the provider can read it, and others can share files with you through it. Each carries its kind in its name, so you can see which one you are saving to. The program never moves files between them. When something should become private, you move it yourself in the file manager, and the provider may keep the old copy for a while.

## Why the program works like this

Nothing is written without a deliberate choice of yours: what is written and where is shown first, and nothing happens until you confirm. rclone's own settings hold your logins and the encryption passwords in a form that can be reversed, so the program reads no more of them than names and types, and keeps no copy. The service file mounts at login, not on demand, so there is one state you can rely on: the folder is there whenever you are logged in.
