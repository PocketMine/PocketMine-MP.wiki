Welcome to the PocketMine-Realms wiki!

This plugin makes your server private on the PocketMine Realms list. To get it listed as a public server read the [requirements](#requirements).

## Install and configure the plugin
1. [Download](https://github.com/PocketMine/PocketMine-Realms/archive/master.zip) the plugin.
2. Unzip and copy the PMRealms.php into your plugins folder.
3. Start and stop the server to create the config file.
4. Go to the plugins/PocketMine Realms/ folder and open the config.yml. (Windows: Don't use notepad)
5. Fill in the ownerName, externalAddress and externalPort. ([Config info](#info)) ([Example](#example))

<a name="info"/>
## Config.yml info
| Name | Type | Description |
| :---: | :---: | :--- |
| __ownerName__ | string | This should be your in-game name on Realms, __case-sensitive__. |
| __externalAddress__ | string | The server external IP or domain. [Get your IP](http://www.whatismyip.com/) |
| __externalPort__ | integer | The port to access the server. __It must be forwarded, if not, players won't be able to join the server.__ [Port Forwarding](http://portforward.com/) |


<a name="example"/>
## Example config.yml
### Make sure you keep the new lines

```
---
ownerName:shoghicp
externalAddress:123.45.67.89
externalPort:19132
```

<a name="requirements"/>
## Public server requirements
1. The server needs to be hosted on a VPS or Dedicated server.
2. You are not allowed to turn on the whitelist.

When you meet these requirements then contact shoghicp on [IRC](#support)

<a name="support"/>
## Support on IRC
#### Connect to IRC with a client or use webIRC
* \#mcpedevs @ irc.freenode.net
* [WebIRC](http://webchat.freenode.net?channels=mcpedevs&uio=d4)
