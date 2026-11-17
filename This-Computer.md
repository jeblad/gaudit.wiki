*This page describes gAudit 0.1.x.*

The first group on Home, **This computer**, says which computer gAudit is looking at, and how far it can trust itself while it does. It has up to three rows.

## The computer

The first row is the computer's name, with the system it runs (for example *Ubuntu 26.10*) and how gAudit checks it (*checked as Debian*). The version is there because releases go out of support: a computer on a release nobody makes updates for any more is a problem no single check can show.

*Checked as* is about gAudit, not about your system: it says which set of checks gAudit uses. Ubuntu, Linux Mint and Debian are all *checked as Debian*, because they share the same package system. *General checks only* means gAudit does not know your system's package system yet, so the checks that depend on it say *Not supported on this system yet*.

## Settings that load code

This row only shows up when gAudit was started with certain **environment variables**. An environment variable is a setting a program gets from whatever starts it: a terminal passes on its own, and the desktop passes on those set when you logged in. A few of them make programs load code from places they name, before their own:

- `LD_LIBRARY_PATH`: folders to look for libraries in before the system's own folders;
- `LD_PRELOAD`: libraries loaded into every program, before anything else;
- `GTK_MODULES`, `GIO_EXTRA_MODULES`, `GST_PLUGIN_PATH` and similar: modules loaded by programs built with GTK, GIO or GStreamer.

They have honest uses. NVIDIA's CUDA, for one, asks you to put `LD_LIBRARY_PATH` in your settings so that programs find its libraries. But they are also exactly what a malicious program on your account would set, to have its code run inside everything you start. gAudit cannot tell the two apart by the name, so it does two things:

1. **It starts itself again without them**, before it opens, so they are not in use while it runs. Code they pointed to may still have run in that first moment, which is why the row is there at all.
2. **It looks at what they point to.** What matters is who can change what is in those folders. If only the administrator can (the folder and every folder above it belong to root, and only root can write to them), nothing on your account can have put code there, and the row is only a recommendation. If you, another account or a group can change it, the row is a warning: that is where code could be planted.

The row leads to a page that lists each variable, every folder or file it names, and who can change it.

### The empty entry

The most common warning is easy to miss: **an empty entry**. A list like `LD_LIBRARY_PATH` uses a colon between folders, and a colon at the start or the end, or two colons in a row, leaves an empty place in the list. An empty place means *the folder the program is started from*. So with

```
LD_LIBRARY_PATH=/usr/local/cuda/lib64:
```

every program you start from a terminal looks for libraries in the folder you are standing in, before the system's own. That folder is usually one of yours, so anything running on your account could put a library there and have it loaded the next time you start a program from it. Tightening the folder's permissions does not help: it is still yours.

It almost always comes from a line like this, written when the variable was empty to begin with:

```
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
```

### Fixing it, file by file

First find where it is set. The page in gAudit shows a `grep` command to copy that lists the lines in the usual places. Then change the line in the file where it is.

**`~/.bashrc`, `~/.profile`, `~/.bash_profile`, `~/.zshrc`** (read by your shell when you open a terminal or log in). Write it so the colon is only added when there is something to put after it:

```
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
```

`${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}` means: if `LD_LIBRARY_PATH` already has a value, a colon followed by that value; otherwise nothing. The same form works in bash, zsh and the plain `sh` that reads `~/.profile`.

**`~/.config/environment.d/*.conf`** (read when you log in to the desktop, by systemd). The same form works there, without `export`:

```
LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
```

**`/etc/environment`** (for every account, changed with administrator rights). This file does not expand variables at all, so write the whole value out, with no colon at either end:

```
LD_LIBRARY_PATH=/usr/local/cuda/lib64
```

Other shells have their own way of writing it; the rule is the same everywhere: no empty place in the list.

Open a new terminal afterwards (or log out and in again for the desktop's settings), and start gAudit again. If every folder now belongs to the administrator, the row is only a recommendation.

### If you did not set it

If you cannot find where a variable comes from, or you do not recognise what it points to, **find out before you change anything**: something on your account may have set it, and removing the line would also remove the trace. The way to be sure the computer is clean is to check it from a USB stick you start it from, so nothing on the computer itself is running.

## The program's self-check

At the level *Thorough*, gAudit checks itself: that its own files are the ones it was released with, and that the gAudit you are using runs its own programs, without settings or code that do not belong to it. It is done by the small part of gAudit that runs with administrator rights, the one part the rest of gAudit cannot change, so it needs your password.

Its files are compared with a list that was signed when gAudit was released. If a file differs, is missing, or a file is there that the list does not name, the row is a warning. That is not proof that someone has changed gAudit: a file changed by hand, or a version installed outside the package system, gives the same result. But while it is so, gAudit's results cannot be relied on.

A copy of gAudit built by someone other than gAudit's own release, such as a distribution's own package, has no signed list, so its files cannot be checked this way, and the row says so. A development build (one run from where it was built) has nothing to compare with either; there the row says *Does not apply*.
