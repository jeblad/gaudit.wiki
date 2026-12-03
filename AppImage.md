## What AppImage is here

AppImage looks for AppImages on your computer and says how old each one is. An AppImage is a program in a single file that you download and run. The check reads the files and runs none of them, and it asks nobody over the network.

## The problem it is meant to solve

An AppImage stands on its own. Nothing updates it, and nothing checks it for you. It carries its own copies of the libraries it needs, and those grow old without anyone noticing. It also runs with all your rights, with no sandbox around it. The older an AppImage is, the more fixes it has missed. The check does not judge the program. It tells you how old your copy is, so you can decide whether to look for a newer one.

## The systems it uses

An AppImage is one file. Inside it is the program together with the libraries it needs, packed as a small filesystem. That is why it runs on most systems without being installed, and also why the system's usual way of keeping software updated does not reach it.

The check also reads a few small files inside the AppImage, without running it: the name and version from its desktop entry, the home page from its metainfo, and for programs made with Electron the GitHub project they name for their own updates. What a file says is shown as the file says it.

The file records when it was built. The check reads that date from inside the file. It does not use the date of the file itself, since copying or downloading changes that.

An AppImage can also carry **update information**, an address that a tool for updating AppImages can use, and a **signature**. The report says when a file lacks either one, and says what each file has. It does not check a signature that is there. The program never runs the update: it knows nothing about the program, and there is no signature to check, so running it is your own responsibility.

The system can keep a program updated for you when it comes as a **package** from your distribution or from its own software source, or as a **Flatpak** or a **snap**. For a program you have as an AppImage, that is usually the better choice, if it exists.

## Where it looks

The check looks in `~/Applications`, `~/.local/bin`, `~/Downloads` and `/opt`. It looks at files directly in those folders, and in `/opt` also one folder further down. An AppImage kept anywhere else is not found, and the report says so. It looks at a file only if its name ends in `.AppImage` or the file can be run, and then it confirms by the file's own marks.

## What the report covers

Each group leads to a page about one kind of problem:

- [[Old AppImages|AppImage-Outdated]]: AppImages built six months ago or more, and AppImages that seem abandoned;
- [[Older Copies Left Behind|AppImage-Older-Copies]]: older copies of a program when a newer copy is on the computer too;
- [[AppImages Without a Signature|AppImage-Signatures]]: AppImages that nothing shows who made;
- [[AppImages Without Update Information|AppImage-Update-Information]]: AppImages that no tool can update;
- [[AppImages With an Unknown Age|AppImage-Age-Not-Known]]: AppImages whose build date could not be read.

AppImages built within the last six months are listed too, as a fact and not as a problem.
