The first group on gAudit's **Home** page, **This computer**, identifies which computer gAudit is checking and how far the program can trust its own environment while doing so. It has up to three rows.

## The computer

The first row shows the computer's name, the operating system it runs (for example, *Ubuntu 26.10*), and how gAudit checks it (*checked as Debian*). The version number is shown because releases eventually go out of support: running a release that no longer receives updates is a problem no individual check can flag.

*Checked as* describes how gAudit handles your system, not the system's own name: it tells you which set of checks the program uses. Ubuntu, Linux Mint, and Debian are all *checked as Debian* because they share the same package system. *General checks only* means gAudit does not support your system's package system yet, so checks that depend on it say *Not supported on this system yet*.

## Settings that load code

This row appears only when gAudit was started with certain **environment variables** set. An environment variable is a setting passed to a program when it starts: a terminal passes on its own variables, and the desktop passes on those set when you logged in. A few of them tell programs to load extra code before their own:

- `LD_LIBRARY_PATH`: folders to search for libraries before the system's own folders;
- `LD_PRELOAD`: libraries loaded into every program before anything else;
- `GTK_MODULES`, `GIO_EXTRA_MODULES`, `GST_PLUGIN_PATH`, and similar variables: modules loaded by programs built with GTK, GIO, or GStreamer.

These have legitimate uses. NVIDIA's CUDA, for example, asks you to set `LD_LIBRARY_PATH` so programs can find its libraries. At the same time, they are exactly what a malicious program on your account could set to inject its code into everything you launch. Since gAudit cannot tell the two apart from the variable name alone, it does two things:

1. **It restarts itself without them** before opening, so they are not active while it runs. Any code they pointed to may still have executed in that first instant, which is why the row appears at all.
2. **It inspects what they point to.** What matters is who can change the contents of those folders. If only the administrator can (the folder and every parent folder belong to [[root|Glossary#root]], and only root can write to them), nothing on your account could have placed code there, and the row is only a **recommendation**. If you, another user, or a group can modify it, the row is a **warning**. That is where unauthorized code could be planted.

Clicking the row opens a page listing each variable, every folder or file it names, and who has permission to change it.

### The empty entry

The most common warning is easy to overlook: **an empty entry**. Lists like `LD_LIBRARY_PATH` use a colon to separate folders. A colon at the start or end, or two colons in a row, leaves an empty slot in the list. An empty slot means *the folder the program was started from*. With

```
LD_LIBRARY_PATH=/usr/local/cuda/lib64:
```

every program you start from a terminal searches for libraries in your current working folder before checking the system folders. That folder is usually one you own, so anything running under your account could drop a library there and have it loaded the next time you run a program from it. Tightening the folder's permissions does not help because the folder is still yours.

This almost always comes from a line like the following, written when the variable was originally empty:

```
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
```

### Fixing it, file by file

First, find where the variable is set. The page in gAudit shows a `grep` command you can copy to search the usual files. Then update the line in whichever file defines it.

**`~/.bashrc`, `~/.profile`, `~/.bash_profile`, `~/.zshrc`** (read by your shell when you open a terminal or log in). Write it so the colon is added only when the variable already has a value:

```
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
```

`${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}` means: if `LD_LIBRARY_PATH` already has a value, insert a colon followed by that value; otherwise, insert nothing. This syntax works in bash, zsh, and the standard `sh` that reads `~/.profile`.

**`~/.config/environment.d/*.conf`** (read by systemd when you log in to the desktop). Use the same syntax without `export`:

```
LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
```

**`/etc/environment`** (applies to every account; requires administrator rights to edit). This file does not expand variables at all, so write the full value directly, with no colon at either end:

```
LD_LIBRARY_PATH=/usr/local/cuda/lib64
```

Other shells have their own syntax, but the rule is the same everywhere: leave no empty slot in the list.

Open a new terminal afterward (or log out and back in for desktop settings), then start gAudit again. If every referenced folder belongs only to the administrator, the row drops to a recommendation.

### If you did not set it

If you cannot find where a variable comes from, or do not recognize what it points to, **investigate before changing anything**: something on your account may have set it, and deleting the line would erase the trace. The only way to be sure a computer is clean is to check it from a bootable USB drive, so nothing on the computer's own disk is running.

## The program's self-check

At the *Thorough* [[report level|Glossary#report-level]] (chosen in the header bar), gAudit checks itself: it verifies that its own files match the ones it was released with, and that it is running its own programs without unexpected settings or foreign code loaded. This check is performed by gAudit's small helper component, which runs with [[administrator rights|Glossary#administrator-rights]] and cannot be altered by the rest of the program. It therefore requires your password.

Its files are checked against a list signed when gAudit was released. If a file differs, is missing, or an extra file is present that the list does not name, the row shows a warning. That is not proof of tampering. A file edited by hand, or a version installed outside the package system, produces the same result. But while it differs, gAudit's results cannot be relied upon.

A copy of gAudit built by someone else, such as a distribution's own package, has no signed release list, so its files cannot be verified this way and the row says so. A development build (run directly from where it was compiled) has no release list to compare against either; there, the row reports *Does not apply*.
