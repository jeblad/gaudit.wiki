## What File Sharing checks

gAudit checks programs that share files directly with other people on the internet, tools that make something on this computer reachable from the internet through a [[tunnel|Glossary#tunnel]], and interactive point-to-point transfer tools. The check runs as your user; at the *Thorough* [[report level|Glossary#report-level]], it also scans folders shared by peer-to-peer programs for files that look like keys or saved passwords. gAudit never deletes downloads or shared files—it reports what can be reached and offers fixes for risky client settings or automatic startup where available.

## The problem it addresses

Peer-to-peer file sharing programs continue sharing their download and shared folders for as long as they run, and many start automatically when you log in. Anyone on the same peer-to-peer network can fetch whatever sits in those folders. If a client also turns on remote control over the network without a password—or with a default password everyone can look up—or opens ports in your router by itself, outsiders can control what the program downloads and shares, or reach it directly from the internet.

## Standing sharing, tunnels, and interactive tools

gAudit separates continuous sharing from tools you trigger only when sending a file:

- **Programs that share**: Clients such as qBittorrent, Transmission, Deluge, Nicotine+, KTorrent, and Fragments share continuously while running. Remote control without a password or with a default password is a **warning**; remote control with an unencrypted password, or automatic router port forwarding (UPnP or NAT-PMP), is a **recommendation**.
- **Tunnels**: Any running tool or system service that opens a **tunnel**—forwarding traffic from the internet straight to a service on this computer—is a **warning**, because it bypasses normal router barriers.
- **Interactive transfers**: Tools such as Warp, magic-wormhole, croc, Warpinator, LocalSend, and OnionShare transfer only between two parties when you exchange a code or share briefly, so they are listed as facts (`ok`). Local listeners such as Warpinator or LocalSend that start automatically at login get a **recommendation** so they do not listen all the time unused.
- **Secrets in what is shared**: At the *Thorough* **report level**, gAudit checks shared folders for [[secrets|Glossary#secret]] such as cryptographic keys, password stores, and login files. See [[A Secret Where Others Can Fetch It|A-Secret-Where-Others-Can-Fetch-It]] for what counts as a secret and how to protect it.

## What the report covers

- **Programs That Share**: Installed peer-to-peer programs, whether they are running or start at login, which download folder they seed from, and whether remote control or router port opening is enabled.
- **Folders Chosen to Share**: Additional folders explicitly configured for sharing inside peer-to-peer clients.
- **Secrets in What Is Shared**: Shown at the *Thorough* **report level**; flags secrets found inside folders shared by these programs.
- **Tunnels**: Active tools or system services making something on this computer reachable from the internet.
- **Interactive Transfers**: Point-to-point and local-network file transfer tools found on the computer, showing what each does and whether it starts at login.
