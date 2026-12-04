Part of [[Cloud Services|Cloud-Services]].

## The problem

Cloud sync clients often place their folders directly inside your home folder, wherever each client happened to default. Scattered like that, it is easy to lose track of which folders are leaving your computer. This page explains how gAudit checks whether your cloud folders are gathered in one place—the **gathering folder**, usually `~/Cloud`.

## What you can do

If you decide to move a cloud folder, always change its location inside that sync client's own settings—never by dragging the folder in your file manager. A sync program that sees its folder vanish may assume you deleted everything and delete those files from the cloud service and every other synced computer. That cannot easily be undone. Each sync client has a setting for where its folder lives, and gAudit never moves cloud folders itself.

You do not have to gather them into one folder. Findings here are always **recommendations** rather than **warnings**, because keeping a folder elsewhere may be intentional.

## Why a row is judged this way

The gathering folder can have a localized name just like the other standard folders in your home directory: `Cloud` in English, `Skytjenester` in Norwegian Bokmål, `Skytenester` in Nynorsk, `Cloudtjenester` in Danish, and `Molntjänster` in Swedish (`SkyTjenester` is also recognized). gAudit checks whether every cloud folder it found sits inside one of these folders. A cloud folder outside it produces a recommendation—and so does having more than one gathering folder, since one is enough and two make it unclear where cloud folders belong.
