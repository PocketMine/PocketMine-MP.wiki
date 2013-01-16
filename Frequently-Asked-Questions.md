## How do I install PHP? / How do I install this Server?
* [Tutorial of Setting up the server](./Setting-up-a-Server)

## How do I connect to the server?
* You'll have to use the complete Minecraft PE version. __(Not the Demo)__
* If the server is running on a machine in the same network, you can join it directly.
* If it's on another network (like online), you must set up a proxy or modify your Minecraft PE. Check [Third-Party Tools](Third-Party-Tools-and-Documentation)


## Do I have to open ports? Do I have to configure port forwarding?
* That depends on how do you want to use the server. If you want to use it in your local network (Wifi), you don't have to configure it.
* Instead, if you want to publish this server on the internet, you've to do it. With this and with any kind of server. Check your router's manual or [search in Google](https://www.google.es/search?q=how+to+open+router+ports) how to do it.

## When I use _start.bat_, it gives me the error "Couldn't find PHP binary in PATH"
* If you've PHP in your server, just add the php directory to the PATH environment variable.
* If not, just use the [Automatic Installer](./Tutorial:-Setting-up-a-Server)

## Survival mode is incomplete! / I cannot pickup blocks!
* The Alpha update was "Full Creative".
* Survival mode will be implementated during the transition from Alpha to Beta
* Check the [TODO](./To-Do) for more information

## When connecting to a server, it says "Outdated Client"!!
* First cause: you've to update your Minecraft PE (currently 5.0.0)
* Also, the server kicks you with this message (Mojang Limitation), so it could be because server white-listing / stop / etc...

## How do I import a Pocket Edition World Save/Map?
* Get the level.dat, entities.dat and chunks.dat and drop these into _data/maps/_
* It will be imported at server start.
* Then, modify the [server.properties](server.properties) so the server loads the new world

## I see columns that get to the sky
* This is a client-side bug. The rewrite of the chunk-sending algorithm would fix this.
* It's only client-side, so re-connect or wait until it's fixed

## How do I install Plugins?
* Grab them from the [Plugin Repository](http://shoghicp.github.com/PocketMine-MP/plugins.html)
* Drop the `*.php` files to the `plugins/` folder
* Run the server