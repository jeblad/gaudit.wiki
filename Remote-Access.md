## What Remote Access checks

gAudit checks what lets another computer see, control, or log in to this computer: desktop sharing, remote login, the **SSH** server, and the login keys stored for your account. It runs as your user and reads settings and service states without changing anything automatically. Where a setting can be tightened safely—such as locking desktop sharing until needed or slowing repeated failed SSH password guesses—the program offers a fix for you to confirm, while leaving network access to [[Firewall]] and leaving routers untouched.

## The problem it addresses

While someone is connected from another computer, the system cannot tell them apart from you in the session they enter. Services that let others in are easy to switch on once and forget, or to leave unlocked so another program can start them later. Even when remote access is kept on deliberately, allowing empty passwords, unthrottled password guessing, or direct administrator login makes it easier for anyone who can reach the computer to break in.

## How logins and locks work

Remote Access reports how a service lets people in as facts, because what fits a workstation or a server depends on how you use it:

- **Locking until needed**: [[Locking|Glossary#locked]] (masking) a service such as Remote Desktop or Remote Login stops GNOME Settings or any other program from starting it until you unlock it again. An unlocked service that is currently off shows as a [[recommendation|Glossary#recommendation]], not a warning.
- **Keys and security keys**: A [[key|Glossary#key]] in your account's `authorized_keys` file lets anyone holding the matching [[key file|Glossary#key-file]] log in without typing a password. A [[security key|Glossary#security-key]] is a hardware device that requires a physical touch—and usually a PIN or fingerprint—so copying a file is not enough.
- **Repeated password guesses**: On OpenSSH 9.8 and newer, the server slows down addresses that keep failing logins unless switched off. On older versions, or when turned off, gAudit warns if SSH accepts passwords and offers a setting file that blocks repeated failures.
- **Exceptions and scope**: If SSH uses `Match` rules for specific users or addresses, or includes unreadable files, gAudit marks the result as **unknown** instead of guessing. Reaching this computer from outside your local network also depends on your [[Firewall]] and your router, which gAudit does not inspect or change.

## What the report covers

- **Remote Desktop**: Whether GNOME Remote Desktop is switched on or unlocked to let another computer view or control the session you are already logged in to.
- **Remote Login**: Whether GNOME's remote login service is switched on or unlocked to let someone open a separate desktop session from the network.
- **SSH**: Whether the OpenSSH server is installed and enabled, which login methods it requires or allows (security keys, keys, passwords, or empty passwords), whether it slows repeated failed logins, and whether `root` can log in directly.
- **Keys for Your Account**: Counts entries in `~/.ssh/authorized_keys`, showing how many are security keys (and require a PIN or fingerprint), how many are [[key files|Glossary#key-file]], and how many gAudit could not classify.
