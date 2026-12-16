Part of [[Cloud Services|Cloud-Services]].

This table lists the cloud services gAudit knows of, with what each says about where your files are kept, under which law, and how they are encrypted. It is **not a complete list**: a service that is not here may exist and may be a good one; gAudit just does not know it. The table says what the services and their documentation say. It does not rate them, and gAudit recommends none of them: what matters to you is yours to weigh.

Checked 2026-12-16, in each service's own documentation unless said otherwise. Most of it is the services' own description of themselves, which few outside have checked.

## What the columns mean

- **Law** is the law the company is under, as an acronym; see [below](#the-laws).
- **Encrypted on the way** is whether files are encrypted on their way between your computer and the service. With end-to-end encryption they are, by how it works. *Not checked* means the sources read did not say.
- **Encrypted where stored** is whether the service encrypts files on its own disks.
- **Encrypted end-to-end** is whether files are encrypted on your computer before they leave, with a key only you hold. Without it, the service decrypts your files itself, for instance to show them on its web page, so it can read them. With it, it cannot.
- **rclone** is whether rclone reaches the service directly, by a backend of its own. rclone can then encrypt files before they leave, whatever the service itself does; see [[Set Up With rclone|Cloud-Services-Set-Up-With-rclone]].
- **Client known** is whether gAudit recognizes a program for the service on this computer.

## The services

| Service | Law | Where files are kept | Encrypted on the way | Encrypted where stored | Encrypted end-to-end | rclone | Client known |
|---|---|---|---|---|---|---|---|
| Box | CLOUD Act (USA) | not checked | yes | yes | only for businesses, with KeySafe | yes | no |
| Dropbox | CLOUD Act (USA) | not checked | not checked | yes | only in encrypted team folders, on business plans | yes | yes |
| Filen | GDPR (Germany) | Germany | yes | yes | yes | yes | no |
| Google Drive | CLOUD Act (USA) | not checked | yes | yes | only for Workspace organizations | yes | through Insync |
| HiDrive (STRATO) | GDPR (Germany) | Germany | yes | yes | as an extra; included on business plans | yes | no |
| Huawei Drive | not confirmed (company in China) | in Europe for users there, as Huawei says | yes | yes | not documented | yes | no |
| iCloud Drive | CLOUD Act (USA) | not checked | not checked | yes | only with Advanced Data Protection, switched on by you | yes | no |
| Internxt | GDPR (Spain) | not checked | yes | yes | yes | yes | no |
| Jottacloud | GDPR (Norway) | Norway | yes | yes | no | yes | yes |
| kDrive (Infomaniak) | nFADP (Switzerland) | Switzerland | yes | yes | not documented | yes | no |
| Koofr | GDPR (Slovenia) | Germany | not checked | yes | only in Koofr Vault | yes | no |
| Mail.ru Cloud | Russia | not checked | not documented | not documented | not documented | yes | no |
| MEGA | Privacy Act (New Zealand) | not checked | yes | yes | yes | yes | yes |
| OneDrive | CLOUD Act (USA) | not checked | not checked | yes | no | yes | yes |
| pCloud | nFADP (Switzerland) | USA or Luxembourg, as you choose | not checked | not checked | only in the paid Crypto folder | yes | yes |
| Proton Drive | nFADP (Switzerland) | Switzerland, Germany and Norway | yes | yes | yes | yes | no |
| Tresorit | nFADP (Switzerland) | Ireland, or Switzerland for customers there | yes | yes | yes | no | yes |
| Yandex Disk | Russia | not checked | not documented | not documented | not documented | yes | no |

Nextcloud and ownCloud run on a server someone sets up, so what holds depends on that server: the law where it stands, and whether its owner has switched encryption on (Nextcloud can encrypt chosen folders end-to-end). rclone reaches them through WebDAV, and gAudit knows their clients.

Some of the companies run their service through other companies or in other countries than their head office; where that is said, it is in the column *Where files are kept*. Who owns MEGA is described differently by different sources.

## The laws

- **GDPR** is the European Union's law on personal data, which also holds in Norway, Iceland and Liechtenstein. It decides how a company may handle what it knows about you, and gives you rights over it.
- **nFADP** is Switzerland's law on personal data, revised in 2023, close to the GDPR in what it requires.
- **CLOUD Act** is a law of the USA that lets its authorities require a company under it to hand over data it holds, also data kept on servers in other countries. It is not a law on personal data.
- **Privacy Act** is New Zealand's law on personal data, from 2020.
- **Russia**: Russian law requires personal data of Russian citizens to be stored in Russia, and has been used to ask services for the keys to their encryption.

A law says what a company must do; it does not say what it does. End-to-end encryption is what keeps a service from reading your files, whatever law it is under.

## Sources

- Box: [Security](https://www.box.com/security), [About KeySafe](https://support.box.com/hc/en-us/articles/31479910481811-About-KeySafe)
- Dropbox: [How security works](https://help.dropbox.com/accounts-billing/security/how-security-works), [Encrypted team folders](https://help.dropbox.com/files-folders/sort-preview/dropbox-vault)
- Filen: [filen.io](https://filen.io/), [Whitepaper](https://cdn.filen.io/whitepaper.pdf)
- Google Drive: [Encrypted files in Drive](https://support.google.com/drive/answer/10519333)
- HiDrive: [HiDrive Business](https://www.strato.de/cloud-speicher/hidrive-business/index.html)
- Huawei: [Huawei Mobile Services privacy](https://consumer.huawei.com/ie/privacy/privacy-for-huawei-mobile-services/)
- iCloud: [iCloud data security overview](https://support.apple.com/102651), [Advanced Data Protection](https://support.apple.com/guide/security/sec973254c5f/web)
- Internxt: [About](https://internxt.com/about), [Drive](https://internxt.com/drive)
- Jottacloud: [Encryption and data security](https://jottacloud.com/en/why-jottacloud/encryption-and-data), [Private encryption keys](https://docs.jottacloud.com/en/articles/1292923-does-jottacloud-support-private-encryption-keys), [Privacy guarantee](https://docs.jottacloud.com/en/articles/1292933-the-jottacloud-privacy-guarantee)
- kDrive: [kDrive encryption](https://www.infomaniak.com/en/support/faq/2462/kdrive-encryption-methods)
- Koofr: [Privacy](https://koofr.eu/privacy-matters/), [Koofr Vault](https://koofr.eu/blog/posts/how-koofr-vault-ensures-zero-knowledge-encryption)
- Mail.ru Cloud: [Ranking Digital Rights, 2020](https://rankingdigitalrights.org/index2020/companies/MailRu)
- MEGA: [Mega (service), Wikiwand](https://wikiwand.com/en/Mega_(service))
- OneDrive: [How OneDrive safeguards your data](https://support.microsoft.com/office/how-onedrive-safeguards-your-data-in-the-cloud-23c6ea94-3608-48d7-8bf0-80e142edd1e1)
- pCloud: [Data regions](https://pcloud.com/data-regions), [Crypto](https://pcloud.com/crypto)
- Proton Drive: [Security](https://proton.me/drive/security)
- Tresorit: [Service and data storage locations](https://support.tresorit.com/hc/en-us/articles/360017472540-Service-and-data-storage-locations)
- Yandex: [Data privacy in Yandex Cloud](https://yandex.cloud/en/security/data-privacy); on requests for its keys, [The Moscow Times, 2019](https://www.themoscowtimes.com/2019/06/04/russias-yandex-pushes-back-against-pressure-to-share-encryption-keys-2-a65870/pdf)
- rclone: [Overview of cloud storage systems](https://rclone.org/overview/)
