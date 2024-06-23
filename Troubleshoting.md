## My Modpack Crashes
There could occur situation that mods in your modpack require some dependency that modpack doesn't provide.

Client crashed, AutoModpack doesn't have any way to fix it right?

Well, in fact... It does!

Thanks to [file structure](https://github.com/Skidamek/AutoModpack/wiki/File-Structure-&-Logic#client) you **can** fix this incompatibility error without manually moving any files on client side! Just drop the required mod to the [modpack](https://github.com/Skidamek/AutoModpack/wiki/Modpack-Creation), re-generate modpack and on client side just start the game again.

## My Mods Have Gone
That's probably because modpack you're using contains the same mod (with the same mod ID)
Behavior of duplicated files from default mods folder and automodpack modpack mods folder should work like this:
- It moves what it can move.
- If the client mod is a duplicate of what modpack contains then it removes it from client so that you don't need to restart game just when you launched it and modpack get updated.
- If you have client mods which require specific mod which is also a duplicate of what modpack contains it should stay.

If it causes you to crash game (which it shouldn't) please report.

### But Why Move These Mods?
Duplicated mods already exists in `~/automodpack/modpacks/<modpack>/mods/`.

Advantages of this solution can be found [there](https://github.com/Skidamek/AutoModpack/wiki/File-Structure-&-Logic#client).