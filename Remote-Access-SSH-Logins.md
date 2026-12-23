Part of [[Remote Access|Remote-Access]].

## The problem

**SSH** lets someone log in to this computer from another one and run commands as if they sat at it. How they prove who they are decides who can get in: anyone who knows or guesses a password, anyone holding a copy of a key file, or only someone with a particular piece of hardware in hand. A desktop computer is often reached now and then, when someone is to fix something, without a key at hand; a server is usually reached with keys kept on another machine. Both are reasonable, so gAudit does not pick one for you. It says what the server requires, and warns only where that falls below every reasonable setup.

## What you can do

Start with what the report says about your server:

- If SSH is installed but you never log in to this computer from another one, the simplest is to switch the server off, or uninstall it.
- If you log in with a password, consider a [[key|Glossary#key]] instead, and best of all a [[security key|Glossary#security-key]] such as a FIDO2 stick. Then switch password logins off in the server's settings.
- If you keep password logins on purpose, make sure something slows repeated failures, so a password cannot be guessed by trying many times. On OpenSSH 9.8 and newer, gAudit can write a setting file of its own for this (see *Slowing repeated failures* below).
- Keep `root` from logging in directly. Log in as yourself and use `sudo` when you need administrator rights.

Who on the network can reach the server at all is decided by the [[Firewall]], and from outside your home also by your router. gAudit leaves both alone.

## How gAudit evaluates this

gAudit reads the server's settings from its files as an ordinary user, with OpenSSH's own rules: the first value wins, included files are followed, and OpenSSH's defaults count for what is not said.

### What the server requires to log in

- **Security key required**: only a hardware key, which verifies you by PIN or fingerprint. A copy of a file is never enough.
- **Key and password**: the server requires both, two factors it enforces itself.
- **Password allowed**: a password or a key, which is what is in force when nothing is set up.

A key alone, a key and a password, or a security key is [[ok|Glossary#ok]]. A password accepted is a [[recommendation|Glossary#recommendation]] to use keys. A login with an empty password, or with no authentication at all, is a [[warning|Glossary#warning]].

### A key and a key file

A key on the server is the lock; a [[key file|Glossary#key-file]] on another computer is what opens it. A key file can be copied without anyone noticing, and the server cannot tell whether a passphrase protects it. A security key keeps its secret inside the hardware, so copying a file is not enough. The group *Keys for Your Account* counts the keys that may log in to your account, and tells security keys apart from key files. It never shows the keys themselves.

### Slowing repeated failures

A password that can get in while nothing slows repeated failures is a warning: anyone who reaches the server can keep trying passwords. OpenSSH 9.8 and newer refuses an address that keeps failing, unless that is switched off. gAudit can write a setting file of its own, with one of two fixed profiles: *Standard*, which spells out OpenSSH's own values so that a later setting cannot switch them off, or *Strict*. It does this only for OpenSSH 9.8 and newer, since an older server refuses the file and may not start. For an older server the page says so, and updating the server is the way. Like every setting gAudit writes, the file is shown before it is written, and "Undo" takes it away again.

Other programs that slow failures, such as `fail2ban`, are not read yet.

### What makes the answer unknown

If the server's settings have `Match` rules, which change the settings for some users or addresses, gAudit does not read them. A setup that looks strict but has such rules is [[unknown|Glossary#unknown]], since an exception could let a password in. The same goes for an included file gAudit cannot read.

`root` logging in directly is a recommendation to keep it from doing so.
