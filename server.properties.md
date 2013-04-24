__server.properties__ is the file wich stores the settings for the Server.

If you are going to edit server.properties it is important that you use the same structure as the original uses, although the order of the lines is arbitrary. The text before the equal sign is the key, which you shouldn't change. The text after the equal sign is the property's value, which you can edit. Lines that begin with # are comments - altering or removing these lines has no effect on the game.


As of the Development release [19aa4bd5](https://github.com/shoghicp/PocketMine-MP/commit/19aa4bd5274445a6c90cea6e4644dacfa8f19d56), you can set those options through the command line.
Example: `php PocketMine-MP.php --port=19135 --max-players=15 --upnp-forwarding=on`

## Server Properties

### server-name
* Default `A Minecraft Server`
* Type __string__
* This is the server name in the Server List

### description
* Default `Server made using PocketMine-MP`
* Type __string__
* Marquee shown in the Server List

### motd
* Default `Welcome @username to this server!`
* Type __string__
* Text that is sent to welcome a player

### server-invisible
* Default _false_
* Type __boolean__
* If _true_, the server won't be shown in Server List (but will send reply packets)

### server-port
* Default _19132_
* Type __integer__
* Port that the server will listen on. Note that the Client will only show servers on the range 19132-19135
 * This port must be [forwarded](http://en.wikipedia.org/wiki/Port_forwarding) if the server is hosted in a network using [NAT](http://en.wikipedia.org/wiki/Network_address_translation) (If you have a home router/firewall).

### memory-limit
* Default _256M_
* Type __integer__ (plus unit suffix)
* Maximum memory that the server will allocate. __The server doesn't work correctly with less than 128M__

### last-update
* Type __integer__
* Used by the ServerAPI to check for updates

### white-list
* Default _false_
* Type __boolean__
* Enables or disables whitelisting

### max-players
* Default _20_
* Type __integer__
* The maximum number of players that can play on the server at the same time

### server-type
* Default `normal`
* Type __string__
* Defines server type shown in server list. (normal, minecon)

### gamemode
* Default _1_
* Type __integer__ (0-2)
* Defines the mode of gameplay, Survival 0, Creative 1, Adventure 2.

### allow-flight
* Default _true_
* Type __bool__
* Allows users to use flight on your server while in Survival mode, if they have a mod that provides flight installed.

### pvp
* Default _true_
* Type __bool__
* Enable PvP on the server

### difficulty
* Default _1_
* Type __integer__ (0-3)
* Level of difficulty of the game, not working at the moment (Survival/Adventure mode only)

### view-distance
* Default _7_
* Type __integer__
* Sets the amount of world data the server sends the client, measured in chunks in each direction of the player.

### spawn-protection
* Default _16_
* Type __integer__
* Determines the radius of the spawn protection.
 * _Note: Setting this to 0 will not disable spawn protection. 0 will protect the single block at the spawn point._

### item-enforcement
* Default _false_
* Type __boolean__
* Forces item checking and inventory sending. Players are unable to hack items into, but won't be able to craft anything. This is enabled always for CREATIVE mode, the option is only applied to SURVIVAL/ADVENTURE mode.

### generator
* Default _blank_
* Type __string__
* Generator name to use as default world generator. (If it not exists, it's reverted to SuperflatGenerator)

### generator-settings
* Default _blank_
* Type __string__
* The settings used to customize world generation.
* Example: `7;24;20x0;2x20;2x1;3x3;2;spawn-surface(24);spawn-radius(10);torches(1)`
 * Bedrock, Sandstone, 20 X Air, 2 X Glass, 2 X Stone, 3 X Dirt, Grass, Set spawn-surface 24, Set spawn-radius 10, Set torches 1

### level-name
* Default _false_
* Type __string__ ( __boolean__ )
* Current world folder name in data/maps/. If false, the server will create a new one using the Default generator

### server-id
* Default _false_
* Type __integer__ ( __boolean__ )
* Server ID. If false, the server will create a new one.

### upnp-forwarding
* Default _false_
* Type __boolean__
* _Only on Windows._ Activates UPnP automatic port forwarding so external users can connect to your server.

### send-usage
* Default _true_
* Type __boolean__
* Sends anonymous usage data to PocketMine.net, including the release version, online users and OS (win, linux, mac)
* These are shown [here](http://stats.pocketmine.net/)

### RCON
RCON is a protocol to allow remote access to the server console. It'll listen y default on the same port as the server, but using TCP.
You can also set the `rcon.port`, `rcon.threads` and `rcon.clients-per-thread` properties, but you'll have to manually add them.

#### enable-rcon
* Default _false_
* Type __boolean__
* Enables RCON in the server

#### rcon.password
* Default _RANDOM_
* Type __string__
* The password that RCON will check. And empty string will cause all the requests to be refused.


### Query
Enables the GameSpy4 UT3 Query Protocol server listener. Used to get information about server. It'll listen on the same port as the server (using the same UDP interface).

#### enable-query
* Default _false_
* Type __boolean__
* Enables Query in the server