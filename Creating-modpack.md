## Adding mods
By default AutoModpack makes modpack containing *every* mod (file ending with .jar) from your `~/mods/` folder on server. Check server config.

## Adding other files
Yes, you can add *anything* to your modpack.

Place file you want in you modpack to `~/automodpack/host-modpack/main/` this path on server translates to clients `~/.minecraft/` (root directory of minecraft instance).

So for example to add more mods create folder `mods` and place there mods so that will be `~/automodpack/host-modpack/main/`**`your-mod.jar`**.

Intuitively to add e.g. resourcepack `~/automodpack/host-modpack/resourcepacks/`**`your-resourcepack.zip`**