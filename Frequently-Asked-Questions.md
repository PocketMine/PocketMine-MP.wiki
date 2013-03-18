## How do I install PHP? / How do I install this Server?
* [Tutorial of Setting up the server](./Setting-up-a-Server)

## How do I connect to the server?
* You'll have to use the complete Minecraft PE version on Adroid/iOS. __(Not the Demo)__
* If the server is running on a machine in the same network, you can join it directly.
* If it's on another network (like online), you must set up a proxy or modify your Minecraft PE. Check [Third-Party Tools](Third-Party-Tools-and-Documentation). The server's external IP is shown at the server start.

## Can other users connect to my server / Do I have to open ports? Do I have to configure port forwarding?
* That depends on how do you want to use the server. If you want to use it in your local network (Wifi), you don't have to configure it.
* Instead, if you want to publish this server on the internet, you've to do it. With this and with any kind of server. Check your router's manual or [search in Google](https://www.google.es/search?q=%28how+to+open+router+ports%29+|+%28port+forwarding%29) how to do it.

## Can PC Minecraft clients connect to this server?
* No

## When I use start script, it gives me the error "Couldn't find PHP binary in PATH"
* Follow the [Setting up a Server Tutorial](./Setting-up-a-Server)

## Survival mode is incomplete!
* Survival mode will be completly implemented during the transition from Alpha to Beta
* Check the [TODO](./To-Do) for more information

## When connecting to a server, it says "Outdated Client"/"Outdated Server"!!
* First cause: you've to update your Minecraft PE (currently 0.6.1)
* Also, the server kicks you with this message (Mojang Limitation), so it could be because server white-listing / stop / etc...

## How do I import a Pocket Edition World Save/Map?
* Get the level.dat, entities.dat and chunks.dat and drop these into the root of _worlds/_
* It will be imported at server start.
* Then, modify the [server.properties](server.properties) so the server loads the new world

## How do I install Plugins?
* _A new Plugin repo is being made_
* Drop the `*.php` or `*.pmf` files to the `plugins/` folder
* Run the server, plugins will get loaded