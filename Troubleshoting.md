## My Modpack Crashes
There can happen situation that mods in your modpack require some dependency that modpack doesn't provide.

Client crashed, AutoModpack doesn't have any way to fix it right?

Well, in fact... It does!

Thanks to [file structure](https://github.com/Skidamek/AutoModpack/wiki/File-Structure-&-Logic#client) you **can** fix this incompatibility error without manually moving any files on client side! 

Just [add the required mod](https://github.com/Skidamek/AutoModpack/wiki/Modpack-Creation) to the modpack, re-generate it and start the game again. (It should update modpack and boot properly)

## My Mods Have Gone
That's probably because modpack you're using contains the same mod (mod with the same mod ID, not necessarily exactly the same)

Behavior of duplicated files from standard mods folder and automodpack modpack mods folder should work like this:
- Basically it moves what it can move.
- If the mod is a duplicate of what modpack contains then it removes it from standard mods folder.
- If you have mods which are also a duplicates of what modpack contains but other non modpack mods require them to work, they should stay.

If it causes you to crash game (which it shouldn't) please report.

### But why move these mods?
Duplicated mods already exists in `~/automodpack/modpacks/<modpack>/mods/`.

Advantages of this solution can be found [there](https://github.com/Skidamek/AutoModpack/wiki/File-Structure-&-Logic#client).