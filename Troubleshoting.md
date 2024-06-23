## Help me, my modpack crashes
There could occur situation that mods in your modpack require some dependency that modpack doesn't provide.

Client crashed, AutoModpack doesn't have any way to fix it right?

Well, in fact... It does!

Thanks to file structure of modpack, AutoModpack as you can see doesn't copy downloaded mods to default minecraft `~/mods/` folder. Mods are keept inside separate folder `~/automodpack/modpacks/<modpack>/mods/`. Thanks to that on boot it can update whole modpack without ever restarting the game. Only after making sure modpack is up-to-date it loads these mods. This is a seamless update.

So what i am drinking to is that you **can** fix this incompatibility error without manually moving any files on client side! Just drop the required mod to the modpack ([how?](https://github.com/Skidamek/AutoModpack/wiki/Creating-modpack#adding-mods)) generate modpack and on client side just start the game again.