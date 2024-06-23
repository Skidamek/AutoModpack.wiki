#### Yes, you can add *anything* to modpack.

#### There are two ways adding content to the modapck.

1. Sync files from server see `syncedFiles` in [config](https://github.com/Skidamek/AutoModpack/wiki/Configuration#server-config-file)
2. Place files to dedicated folder for modapck `~/automodpack/host-modpack/main/` this path on server translates to clients `~/.minecraft/` (root directory of minecraft instance).
So for example to add more mods create folder `mods` and place there mods so that will be `~/automodpack/host-modpack/main/`**`your-mod.jar`**.
So for example to add more mods create folder `mods` and place there mods so that will be `~/automodpack/host-modpack/main/`**`your-mod.jar`**.

#### With default [config](https://github.com/Skidamek/AutoModpack/wiki/Configuration#server-config-file) AutoModpack creates modpack containing *every* mod (file ending with .jar) from server `~/mods/` folder.