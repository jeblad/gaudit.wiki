Part of [[AppImage]].

## The problem

An **AppImage** (a standalone application file) without a [[signature|Glossary#signature]] gives you no cryptographic proof of who built it or whether it is unchanged since it was published. You have only the word of whichever website you downloaded it from. This page explains why gAudit marks unsigned AppImages as a **warning** (even though many AppImages do not include a signature) and what you can do instead.

## What you can do

Ask the project to sign its AppImage releases, or switch to a package format where your system verifies the publisher automatically: a **package** from your distribution or the developer's **software source**, or a **Flatpak** or **snap**.

If the project publishes a [[checksum|Glossary#checksum]] (a short fingerprint of the file's contents), you can compare it with your downloaded file. Each AppImage detail page in gAudit provides a `sha256sum` command you can copy to print the file's checksum. A matching checksum confirms the file is the one the project published, provided you fetched the checksum from a source you trust. A checksum listed on the exact same download page as an untrusted mirror proves little, since anyone who can replace the file there can replace the checksum too.

If you download a newer AppImage that *does* carry a signature, the detail page for the older AppImage offers a step to check it. Select the downloaded file, and gAudit verifies its signature without running the file. You can also paste a [[fingerprint|Glossary#fingerprint]] (the unique ID of a signing key) from the project's official website so gAudit confirms it matches. If you do not enter a fingerprint, gAudit shows the fingerprint it found inside the file so you can compare it yourself.

## Why missing signatures are a warning

An AppImage can embed an OpenPGP signature inside the file. Rather than signing the entire file directly, AppImageKit (the tool that builds AppImages) signs a 64-character SHA-256 checksum text calculated with both the signature and public-key sections zeroed out, and embeds the signer's public key alongside it. The AppImage specification (a 2016 draft) states only that the signature section is either empty or holds a valid signature, and gAudit follows AppImageKit's layout. An unsigned AppImage has that section empty. In the main report, gAudit checks only whether the section contains data.

What a signature check can prove depends on where the key comes from. Verifying an AppImage against the public key embedded inside the file itself proves only that the file has not changed since whoever holds that key signed it. It does not prove *who* that signer is, because anyone can repackage a file, sign it with their own key, and embed that key too. Only comparing the key's fingerprint against one published independently by the project links the file to that project. That is why gAudit asks you for the fingerprint instead of looking it up or keeping its own key table. Maintaining a list of keys would mean gAudit vouching for those projects.

AppImageKit's own verification tool works the opposite way: it ignores the embedded key and checks only against keys already in your personal keyring. gAudit uses the key inside the file instead and tells you clearly which key signed it.

gAudit never checks signatures automatically during the main report. It only states whether a signature is present. It runs signature verification only when you select a downloaded file on an AppImage's detail page.
