#### What is Stitch?

Stitch is a plugin API for Cloth based on the Lua language. You write your plugins as Lua files, and Cloth will automatically detect, load, and call them as needed when placed in Cloth's plugins folder.

Stitch is designed around the concept of "Hooks". Each Hook represents an event like the server initializing, or a block being placed. When a hook happens, if your plugin uses that hook, your plugin will be called and supplied the neccessary parameters. Stitch calls a specific function for each hook.


***

#### API Docs

###### provided classes
In order to  allow you to interface with the game and its systems, Stitch provides multiple minecraft classes to Lua plugins. These classes are listed below, with their Lua names.

`minecraft_server` : The main server class which handles loading everything else in.
`world` : The server's world object, containing data about the world.
`property_manager` : The class for interfacing with the server.properties file.
`gamerule_manager` : The class for interfacing with the server.gamerules file.

###### hooks
 `OnServerInit` : Called when Cloth's main class is loaded, before the Minecraft server class is initialized and the gameloop started.

#### Example Plugin
The cloth repository has an [example plugin ](https://github.com/Luminoso-256/Cloth-Server/blob/main/res/example_plugin.lua). Feel free to take a look!
