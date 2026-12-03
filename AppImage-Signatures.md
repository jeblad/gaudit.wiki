Part of [[AppImage]].

## The problem

An AppImage without a signature gives you nothing that shows who made it, or that it is unchanged since it was made. You have only the word of the place you got it from. This page is about AppImages that have no signature, and about what you can do for them. The report calls this a warning, however many other AppImages lack a signature too.

## What you can do

Ask the project for a signed version. You can also get the program in a form where the system checks where it comes from: a package from your distribution or from the program's own software source, or a Flatpak or a snap.

If the project publishes a **checksum** for the file, you can compare it with the file's own. The page for each AppImage shows a command that prints the file's checksum, `sha256sum` followed by the file. A matching checksum shows that this is the file the project published, but only if you got the checksum from a place you trust. A checksum shown on the same page as the download proves little, since whoever can change the file can change the checksum too.

If you have downloaded a newer version that does carry a signature, the page for the old AppImage has a step for it: you choose the downloaded file, and the program checks the signature. The program never runs the file. You can also enter a **fingerprint** from the project's own site. A fingerprint is a long number that names a key, and it is what ties a signature to the project. Without one, the program can show the fingerprint it found, and you can compare it yourself.

## Why it is a warning

An AppImage can carry a signature inside the file. The signature is made with an OpenPGP key. It does not cover the file itself but a text of 64 characters, the file's SHA-256 checksum, which is calculated with the two sections that hold the signature and the key filled with zeros. The signer's public key is stored in the file too. AppImageKit, which makes AppImages, does it this way. The AppImage specification, a draft from 2016, says only that the signature section is empty or holds a valid signature, and the program follows what AppImageKit's source does. An image without a signature has the section empty. The report reads whether the section holds something, and nothing more.

What the check can show is limited by where the key comes from. A signature that is valid against the key stored in the file shows that the file is unchanged since it was signed by whoever holds that key. It does not show who that is, since anyone can sign a repackaged file with a key of their own and store it in the same place. Only a fingerprint you have from the project itself, compared with the key that made the signature, ties the file to the project. That is why the program asks you for it and does not look it up. A table of keys for known programs would mean the program vouching for them.

AppImageKit's own tool for checking works the other way: it ignores the key in the file and uses the keys already in your own keyring. The program does not do that. It checks against the key in the file, and tells you which key it is.

The report does not check the signatures of the files it finds. It says that a signature is there, and that the program has not checked it. It checks one only when you choose a downloaded file on the page for an old AppImage.
