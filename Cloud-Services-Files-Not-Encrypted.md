*This page describes gAudit 0.1.x.* Part of [[Cloud Services]].

When encryption is set up with rclone, the encrypted files are kept in one folder at the service, `Encrypted`. Files that were there before, or were put there another way (the service's website, its own app, another computer), lie outside it, and the provider can read them. If only the private disk is mounted, you do not see them on your computer.

This group says whether such files are there.

## When the program looks

Only when you ask. Finding out means asking the service over the network, so it is never done when the report is made, and never on Home. A row says *not looked for* until you press the button on its page.

The page runs `rclone lsf` with rclone's own login, lists the top level of the service without the encrypted folder, and counts. Only how many comes back; no name is kept or shown.

The row is not shown when the shareable disk is set up: then those files are in sight already.

## How the row is judged

- **A warning** when there are files outside the encrypted folder: the provider can read them. This also reaches Home. The page says to set up the shareable disk, to share them, or to move what is to be private to the private disk.
- **Fine** when everything is in the encrypted folder.
- **Unknown** when the service did not answer, or rclone could not reach it.
- **Cannot be told apart** when the encryption covers the whole service: then files that are not encrypted cannot be seen from outside.

Only the top level is looked at. Files deeper down, in a folder that is not encrypted, are counted as that folder.

The program moves nothing: you move files yourself, in the file manager.
