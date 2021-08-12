Download the latest mpk: https://github.com/fabianblum/CryoFall_PvPvEServerBundle/releases/latest/download/PvPvEServerBundle.mpk

Download and copy the mpk to the folder

`C:\Users\<user>\Documents\AtomicTorchStudio\CryoFall\Mods`

And add in the `C:\Users\<user>\Documents\AtomicTorchStudio\CryoFall\ModsConfig.xml` the following entry `<mod>PvPvEServerBundle</mod>`

The file should look like:

```xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<mods>
  <mod>core_1.0.0</mod>
  <mod>PvPvEServerBundle</mod>
</mods>
```

**It is not working**

Sometimes Cryofall checks not the documents directory for mods. In this case also check the path `C:\Users\<user>\AppData\Local\AtomicTorchStudio\CryoFall\Mods`

Still not working
If its still not working enable the Dev Console in the game. Restart the game and open the console `~` scroll to the very upper there you should see the Mod path the game is checking. Place you mod there.

And now you should be able to join the PvPvE Server