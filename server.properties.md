__server.properties__ is the file wich stores the settings for the Server.

If you are going to edit server.properties it is important that you use the same structure as the original Minecraft uses, although the order of the lines is arbitrary. The text before the equal sign is the key, which you shouldn't change. The text after the equal sign is the property's value, which you can edit. Lines that begin with # are comments - altering or removing these lines has no effect on the game.


As of the Development release [19aa4bd5](https://github.com/PocketMine/PocketMine-MP/commit/19aa4bd5274445a6c90cea6e4644dacfa8f19d56), you can set those options through the command line.
Example: `./start.sh PocketMine-MP.php --port=19135 --max-players=15 --pvp=off`

## Server Properties

| Key | Type | Default Value | Description |
| :---: | :---: | :---: | --- |
| __allow-flight__ | boolean | false | Allows users to use flight on your server while in Survival mode, if they have a mod that provides flight installed. If enabled, they will be kicked after flying for 5 seconds. Disabling this will remove the player speed limit. |
| __difficulty__ | integer (0-3) | 1 | Level of difficulty of the game, Survival/Adventure mode only. `0 => Peaceful, 1 => Easy, 2 => Normal, 3 => Hard` |
| __enable-query__ | boolean | true | Enables the GameSpy4 UT3 Query Protocol server listener. Used to get information about the server. It'll listen on the same port as the server (using the same UDP interface). |
| __enable-rcon__ | boolean | false | RCON is a protocol to allow remote access to the server console. It'll listen y default on the same port as the server, but using TCP. You can also set the `rcon.port`, `rcon.threads` and `rcon.clients-per-thread` properties, but you'll have to manually add them. |
| __rcon.password__ | string | random value | The password that RCON will check. And empty string will cause all the requests to be refused. |
| __gamemode__ | integer (0-3) | 0 | Defines the mode of gameplay. `0 => Survival, 1 => Creative, 2 => Adventure, 3 => Spectator` |
| __generator-settings__ | string | _blank_ | The settings used to customize Superflat world generation. See [Superflat on the MC Wiki](http://www.minecraftwiki.net/wiki/Superflat) for possible settings and examples. |
| __hardcore__ | boolean | false | If enabled, players will be permanently banned if they die. |
| __level-name__ | string | world | Default world name. If it doesn't exist, the server will create a new one using the Default generator. |
| __level-seed__ | string | _blank_ | A seed for your world. |
| __level-type__ | string | DEFAULT | Determines the type of map that is generated. `DEFAULT => Standard world, FLAT => A flat world` |
| __max-players__ | integer | 20 | The maximum number of players that can play on the server at the same time. |
| __server-type__ | string | normal | Defines server type shown in server list. `normal, minecon` |
| __server-name__ | string | _Minecraft: PE Server_ | Server name in the Client server list. |
| __description__ | string | _Server made using PocketMine-MP_ | Marquee shown in the Client server list. |
| __motd__ | string | _Welcome @player to this server!_ | Message that is sent to welcome a player. |
| __pvp__ | boolean | true | Enable PvP on the server, allowing players to damage each other directly. |
| __server-ip__ | string | _blank_ | Set this if you want the server to bind to a particular IP. __It is strongly recommended that you leave server-ip blank!__ |
| __server-port__ | integer (1-65534) | 19132 | Port that the server will listen on. Note that the client will only show servers on the range 19132-19135. __To be accesible over the internet, this port must be [forwarded](http://en.wikipedia.org/wiki/Port_forwarding) if the server is hosted in a network using [NAT](http://en.wikipedia.org/wiki/Network_address_translation) (If you have a home router/firewall).__ |
| __send-usage__ | boolean | true | Sends anonymous usage data to PocketMine.net, including the release version, online users and OS (Win, Linux, Mac). These are shown [here](http://stats.pocketmine.net/). |
| __spawn-animals__ | boolean | true | Determines if animals will be able to spawn. __Random spawns will be implemented in the future.__ |
| __spawn-monsters__ | boolean | true | Determines if monsters will be able to spawn. __Random spawns will be implemented in the future.__ |
| __spawn-protection__ | integer | 16 | Determines the radius of the spawn protection. Only OPs will be able to place/break blocks inside. _Note: Setting this to 0 will not disable spawn protection. 0 will protect the single block at the spawn point. You can disable this using -1 as the value._ |
| __view-distance__ | integer | 10 | Sets the amount of world data the server sends the client, measured in chunks in each direction of the player. |
| __white-list__ | boolean | false | Enables or disables whitelisting. |
| __upnp-forwarding__ | boolean | false | __Only available on Windows.__ Tries UPnP automatic port forwarding. |
| __memory-limit__ | integer (plus unit suffix) | _128M_ | Maximum memory that the server will allocate. __The server won't work correctly with less than 128M__ |
| __enable-advanced-cache__ | boolean | false | Enables advanced caching features on PocketMine-MP. This requires more memory than normal. |