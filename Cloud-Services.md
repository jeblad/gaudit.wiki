*This page describes gAudit 0.1.x.*

Cloud Services finds the programs that keep a copy of your files with a **cloud service** (Dropbox, Google Drive, OneDrive, Nextcloud, Jottacloud and others), and says who can read what is sent there.

A cloud service keeps your files on its own computers, so you can reach them from anywhere and share them. A program on your computer keeps a folder **in step** with it: what you put in the folder is sent to the service, and what changes there comes back. Whoever runs the service, the **provider**, can read your files unless they are **encrypted** before they leave your computer, with a key only you have.

*The aim:* that you know which of your folders leave the computer, where they go, and who can read them there.

## What the report rests on

The program looks for known programs, in places it knows of, typically where they keep their settings and folders. A program it does not know, or one set up in an unusual way, is not found. A report with nothing found only means that the program found nothing; a cloud storage program may still be there. The report says so at the top, and its *Read more* leads here.

Each group in the report has its own page with its rules:

- [[Cloud Services on This Computer|Cloud-Services-Found]]: which programs and folders, and how each is judged;
- [[Mounted at Login|Cloud-Services-Mounted-at-Login]]: cloud folders that are connected each time you log in;
- [[Files Not Encrypted|Cloud-Services-Files-Not-Encrypted]]: files at a service outside the encrypted folder;
- [[Secrets in Cloud Folders|Cloud-Services-Secrets]]: keys and stored logins where a cloud service gets them;
- [[Where the Cloud Folders Are|Cloud-Services-Where-the-Folders-Are]]: whether the cloud folders are gathered in one place.

The report's levels only add groups: a *Quick* report has some of them, *Thorough* has more. Where a group behaves differently at a level, its page says so.

## Set Up With rclone

Beside the report, the plugin has a page that helps you set up a cloud service with **rclone**, a program whose source code is open, that the system keeps up to date, that logs in on your computer only, and that can encrypt your files before they leave. rclone is one way among several: a service's own program, a program made by others, or what your desktop has built in can do the same, and the report finds those too.

You run rclone's own commands yourself, in a terminal; the page shows what to answer to each question. The program writes nothing but the small service file that connects the folder at each login, and only when you press the button.

With encryption, an account becomes two folders, called **disks** here:

- a **private** disk, `Dropbox (private)`: what you put there is encrypted before it leaves, so the provider sees only that files are there and how large they are;
- a **shareable** disk, `Dropbox (shared folder)`: the account as it is, which the provider can read and others can share with you.

Each disk is named with its kind, so you see which one you are saving to. The program never moves files between them: you do that yourself, in the file manager.
