## What AppImage checks

The **AppImage** check in gAudit searches common folders on your computer for AppImages and reports how old each copy is. An **AppImage** is an application distributed as a single file that you download and run directly. gAudit inspects these files without running any of them and without making any network requests.

## The problem it addresses

An AppImage stands completely on its own: nothing updates it automatically, and nothing checks it for you. Each AppImage bundles its own copies of the libraries it needs, which quietly grow outdated over time, and it runs with all your user permissions and no [[sandbox|Glossary#sandbox]] (isolation boundary) around it. The older an AppImage is, the more security fixes it has likely missed. gAudit does not judge the application itself, but only tells you how old your copy is. Whether to look for a newer version is up to you.

## How AppImages work

Inside a single AppImage file, the application and its supporting libraries are packed together as a small filesystem. That is why it can run on most Linux distributions without being installed. It is also why your system's normal update mechanism never reaches it.

gAudit reads a few small metadata files from inside the AppImage without executing it: the application name and version from its desktop entry, and the home page from its metainfo. Applications built with Electron also list a GitHub project for updates, and gAudit reads that too. Whatever the file states is displayed as written.

Each AppImage also stores a build date inside the file. gAudit reads that internal date rather than the file's modification time on disk, since downloading or copying a file changes its disk timestamp.

An AppImage may also contain **update information** (an address an AppImage updater tool can use) and a [[signature|Glossary#signature]] (a cryptographic mark showing who built the file). The report notes when either is missing and shows what each file contains. It does not automatically verify signatures inside the main report, and gAudit never runs an update tool itself: it has no built-in knowledge of these standalone apps, and without a verified signature, updating them is your responsibility.

Whenever an application is available as a [[package|Glossary#package]] from your distribution or its own [[software source|Glossary#software-source]], or as a **Flatpak** or **snap**, your system can keep it updated automatically. Choosing one of those formats is usually better than using an AppImage, if available.

## Where gAudit looks

gAudit checks `~/Applications`, `~/.local/bin`, `~/Downloads`, and `/opt`. It looks at files directly inside those folders, and in `/opt` it also checks one folder deeper. Any AppImage stored elsewhere is not included, and the report says so. It examines a file only if its name ends in `.AppImage` or it is marked executable, and then confirms that it is an AppImage from the file's internal markers.

## What the report covers

Each section in the report links to a page about that type of finding:

- [[Old AppImages|AppImage-Outdated]]: AppImages built six months ago or more, and ones that appear abandoned;
- [[Older Copies Left Behind|AppImage-Older-Copies]]: older copies of an application when a newer copy is also on the computer;
- [[AppImages Without a Signature|AppImage-Signatures]]: AppImages with nothing proving who made them;
- [[AppImages Without Update Information|AppImage-Update-Information]]: AppImages that no updater tool can update automatically;
- [[AppImages With an Unknown Age|AppImage-Age-Not-Known]]: AppImages whose build date could not be read.

AppImages built within the last six months are listed too, as information rather than a problem.
