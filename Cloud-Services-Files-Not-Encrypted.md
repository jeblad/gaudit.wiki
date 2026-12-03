Part of [[Cloud Services]].

## The problem

When encryption is set up with rclone, the encrypted files are kept in one folder at the service, called `Encrypted`. Files that were there before, or that were put there another way, through the service's website, its own app or another computer, lie outside it, and the provider can read them. If only the private disk, which is where the encrypted files show up, is mounted, you do not see them on your computer. This page is about finding out whether such files are there, and what to do if they are.

## What you can do

The program looks only when you ask. Finding out means asking the service over the network, so it is never done when the report is made, and never on Home. Until you press the button on the page, the row says *not looked for*. The page then runs `rclone lsf` with rclone's own login, lists the top level of the service without the encrypted folder, and counts. Only the number comes back, and no name is kept or shown.

If there are files outside the encrypted folder, you have three ways out: set up the shareable disk, a second folder that shows the account as it is, which brings them in sight, share them on purpose, or move what should be private into the private disk. The program moves nothing, so you move files yourself, in the file manager. The provider may keep an old copy for a while after you move a file.

## Why a row is judged as it is

Files outside the encrypted folder are a warning, since the provider can read them, and the warning also reaches Home. When everything is in the encrypted folder the row is fine. It is unknown when the service did not answer, and the files cannot be told apart when the encryption covers the whole service, since the unencrypted ones cannot then be seen from outside.

Only the top level is looked at. Files deeper down, in a folder that is not encrypted, count as that folder. The row is not shown when the shareable disk is set up, because those files are then in sight already.
