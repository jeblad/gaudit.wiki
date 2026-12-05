Part of [[Cloud Services|Cloud-Services]].

## The problem

Cloud sync clients often place their folders directly inside your home folder, wherever each client happened to default. Scattered like that, it is easy to lose track of which folders are leaving your computer. This page explains how gAudit checks whether your cloud folders are gathered in one place, a single **folder for cloud folders**, usually `~/Cloud`.

## What you can do

If you decide to move a cloud folder, always change its location inside that sync client's own settings. Never drag the folder in your file manager. A sync program that sees its folder vanish may assume you deleted everything and delete those files from the cloud service and every other synced computer. That cannot easily be undone. Each sync client has a setting for where its folder lives, and gAudit never moves cloud folders itself.

You do not have to gather them into one folder. Findings here are always **recommendations** rather than **warnings**, because keeping a folder elsewhere may be intentional.

## Why a row is judged this way

The folder for cloud folders has a name in your language, like the other standard folders in your home directory. It is `Cloud` in English and `Skytjenester` in Norwegian Bokmål, for example. gAudit knows the names in several languages, and more will be added. It checks whether every cloud folder it found sits inside a folder with one of those names. A cloud folder outside it produces a recommendation. So does having more than one such folder, since one is enough and two make it unclear where cloud folders belong.
