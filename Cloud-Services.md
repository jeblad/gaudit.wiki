## What Cloud Services is here

Cloud Services looks for the programs on your computer that keep a folder in step with a cloud service, such as Dropbox, Google Drive, OneDrive, Nextcloud or Jottacloud, and says who can read what they send away. It reads each program's own settings and never starts the program.

## The problem it is meant to solve

A cloud service keeps your files on someone else's computers. That is what makes them reachable from anywhere, and it is also why the service matters: whoever runs it can read your files, unless they were encrypted on your computer before they left, with a key only you have. Most people do not know which of their folders leave the computer, where they go, or who can read them there. The program does not judge the service. It tells you which folders leave, and what is known about who can read them, so you can decide whether that suits what you keep in them.

## The systems it uses

A **cloud service** keeps your files on a company's computers, and the **provider** is whoever runs them. A **sync client** is the program on your computer that keeps a folder in step with the service: what you put in the folder is sent up, and what changes there comes back. Most services have their own, and some have clients made by others.

Whether the provider can read your files depends on the **encryption**. Some services encrypt before the files leave your computer, with a key only you hold. Most do not, and a few leave the choice to you.

**rclone** is a program that can connect to many services, and can encrypt before anything leaves. It can show a service as a folder on your computer, which is called **mounting** it. When you set up encryption with it, one account becomes two folders, called **disks** here: a *private* one whose files are encrypted before they leave, and a *shareable* one that is the account as it is.

The program also looks at where the cloud folders are. Gathered under one folder, usually `~/Cloud`, the **gathering folder**, they give you one place to see what leaves.

## What the report covers

The program looks for programs it knows, in the places where they keep their settings and folders. A program it does not know, or one set up in an unusual way, is not found. A report with nothing found therefore only means that nothing was found, and a cloud storage program may still be there. The report says so at the top, and its *Read more* brings you here.

Each group leads to a page about one kind of problem:

- [[Cloud Services on This Computer|Cloud-Services-Found]]: the programs and folders themselves, and who can read them;
- [[Mounted at Login|Cloud-Services-Mounted-at-Login]]: folders that are connected each time you log in;
- [[Files Not Encrypted|Cloud-Services-Files-Not-Encrypted]]: files at a service outside its encrypted folder;
- [[A Secret Where Others Can Fetch It|A-Secret-Where-Others-Can-Fetch-It]]: keys and stored logins that ended up in a cloud folder;
- [[Where the Cloud Folders Are|Cloud-Services-Where-the-Folders-Are]]: whether the folders are kept in one place.

The higher report levels add groups. Where a group behaves differently at a level, its page says so. Beside the report there is also a page that helps you set up a service with rclone: [[Setting Up a Service With rclone|Cloud-Services-Set-Up-With-rclone]].
