## What Cloud Services checks

The **Cloud Services** check in gAudit looks for programs on your computer that sync folders with a cloud service (such as Dropbox, Google Drive, OneDrive, Nextcloud, or Jottacloud) and tells you who can read what they upload. gAudit reads each sync program's settings directly and never starts those programs itself.

## The problem it addresses

A cloud service stores your files on someone else's servers. That is what makes them accessible from anywhere, and it is also why it matters for security: whoever runs the service can read your files unless they are encrypted on your computer before leaving, using a key only you hold. Most people do not have a clear picture of which folders are leaving their computer, where they go, or who can read them there. gAudit does not judge the service itself. Instead, it shows which folders leave the computer and what is known about who can read them, so you can decide whether that matches what you keep in them.

## How cloud syncing works here

A **cloud service** stores your files on a company's servers, and the **provider** is whoever operates those servers. A **sync client** is the program on your computer that keeps a local folder in sync with the service: files you put in that folder are uploaded, and remote changes are downloaded back. Most services provide their own client, and some also work with third-party clients.

Whether the provider can read your files depends on **encryption**. A few services encrypt files before they leave your computer, using a key only you control. Most do not, and some make client-side encryption optional.

**rclone** is a tool that connects to many cloud services and can encrypt files before uploading them. It can also present a remote service as a folder on your computer, known as **mounting** it. When you set up encryption with rclone, one cloud account appears as two separate folders (called **disks** here): a *private* disk whose files are encrypted before leaving, and a *shareable* disk showing the account as it is.

gAudit also checks where your cloud folders live. Keeping them gathered under a single folder gives you one clear place to see what leaves your computer. This folder for cloud folders is usually `~/Cloud`.

## What the report covers

gAudit looks for sync clients it knows about, in the standard places where they store their settings and folders. A program it does not know, or one configured in an unusual location, will not be detected. An empty report therefore means only that gAudit found nothing it recognizes. A cloud sync program may still be installed.

Each section of the report links to a page about that specific issue:

- [[Cloud Services on This Computer|Cloud-Services-Found]]: the sync clients and folders found, and who can read their contents;
- [[The Cloud Services gAudit Knows|Cloud-Services-Known]]: the services gAudit recognizes, with what their own documentation says about each;
- [[Mounted at Login|Cloud-Services-Mounted-at-Login]]: cloud folders set up to connect automatically when you log in;
- [[Files Not Encrypted|Cloud-Services-Files-Not-Encrypted]]: files stored at a service outside its encrypted folder;
- [[A Secret Where Others Can Fetch It|A-Secret-Where-Others-Can-Fetch-It]]: keys and stored passwords found inside a synced cloud folder;
- [[Where the Cloud Folders Are|Cloud-Services-Where-the-Folders-Are]]: whether your cloud folders are gathered in one place.

Higher [[report levels|Glossary#report-level]] (chosen in gAudit's [[header bar|Glossary#header-bar]]) include more sections; where a section behaves differently at another level, its page explains how. Alongside the report, there is also a guide that helps you set up an encrypted service with rclone: [[Setting Up a Service With rclone|Cloud-Services-Set-Up-With-rclone]].
