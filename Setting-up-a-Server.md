#### Choose your OS and follow the instructions to get started.

* [Windows](#windows)
* [Linux](#linux) / [Raspberry Pi](#rpi)
* [Mac](#mac)
* [Android](#android)
* [iOS](#ios)

When you successfully installed the server check the [documentation](Documentation) for more information.

<a id="windows"/>
## Instructions for ![](http://www.pocketmine.net/windows-icon.png) Windows
### Step 1
#### Windows XP / 2003 Server
* Download the [PHP 5.4 Binaries](https://sourceforge.net/projects/pocketmine/files/builds/PHP_5.4.19_x86_Windows.zip) compatible with Windows XP
* Download the desired PocketMine-MP ZIP file
* Extract the PHP archive and the PocketMine-MP archive in the same directory

#### Windows Vista / 7 / 8 / 2008 Server / 2012 Server
* Download and run the __PocketMine-MP Installer from the homepage__

### Step 2
* Run __"start.cmd"__, or start _"PocketMine-MP.php"_
* Close it typing _"stop"_ in the Console
* Edit the [server.properties](server-properties) to suit your needs

<a id="linux"/><a id="rpi"/>
## Instructions for ![](http://www.pocketmine.net/linux-icon.png) Linux / ![](http://www.pocketmine.net/raspberry-icon.png) Raspberry Pi
### Step 0 - Dependencies
* You may have to install `perl`, `gcc`, `make`, `automake`, `libtool`, `autoconf` and `m4`. If you want to compile from x86_64, you may have to install `gcc-multilib`. Try doing the __Step 1__ first to see if you need them.

* __![](http://shoghicp.github.com/PocketMine-MP/debian-icon.png) Debian__ _(Ubuntu, Linux Mint, Raspbian and [others](http://en.wikipedia.org/wiki/List_of_distributions_based_on_Debian#Debian-based))_ users can install these dependencies running this as __root__: `apt-get -f -y install && apt-get -y install m4 automake autoconf make gcc libtool`

### Step 1
* `curl -sL http://cdn.pocketmine.net/installer.sh | bash -s -`
* If the above does not work, use `wget -q -O - http://cdn.pocketmine.net/installer.sh | bash -s -`

### Step 2
* Run `./start.sh`
* The server starts and creates all default files
* Close it typing _"stop"_ in the Console
* Edit the [server.properties](server-properties) to suit your needs

<a id="mac"/>
## Instructions for ![](http://www.pocketmine.net/apple-icon.png) Mac


### Step 1
* Open the __[Terminal](http://www.ehow.com/how_8308841_open-macbook-terminal.html)__
* Run `curl -sL http://cdn.pocketmine.net/installer.sh | bash -s - -v master`

### Step 4
* Type `./start.sh`
* The server starts and creates all default files
* Close it typing _"stop"_ in the Console
* Edit the [server.properties](server-properties) to suit your needs

<a id="android"/>
## Instructions for ![](http://www.pocketmine.net/android-icon.png) Android

__You must be rooted (or at least partial-rooted) and with a way to drop files and open a Terminal console.__ You may be able to run this without rooting, but you can't run binaries from the SD Card

### Step 1
* Grab the stable or development release of [PocketMine-MP](http://www.pocketmine.net/) and place it into a folder in your computer.

### Step 2
* Download the latest [PHP_5.X.X_Android_ARMv7.zip](https://sourceforge.net/projects/pocketmine/files/builds/) and extract it into the folder where you placed PocketMine-MP. The _bin/_ folder should be where _PocketMine-MP.php_ is.

### Step 3
* Create a folder in your Android device under _/data/local_ being root.
* Copy the PocketMine-MP folder from your computer to that folder you've just created in your Android device.

### Step 4
* Open the Terminal and go to that directory. Do `chmod 0755 bin/php`
* Go to the place where you want to install PocketMine-MP (using `cd`)
* Run `bin/php PocketMine-MP.php` in that folder from the terminal. The server should start. You can't use the start.sh script unless you modify it.

<a id="ios"/>
## Instructions for ![](http://www.pocketmine.net/apple-icon.png) iOS

__Your device must be jailbroken in order to run the server.__

### Step 1
* Add `http://cydia.pocketmine.net` to your Cydia sources
* Install `PHP 5.5 for PocketMine-MP`

### Step 2
* Install MobileTerminal or OpenSSH
* Start the Terminal app or connect with SSH to your device
* Now you can run the server with `/var/mobile/Media/PocketMine-MP/start.sh`

__Note: When you close the terminal session the server will also stop running. Use `screen` to keep it running in the background.__

PocketMine-MP is installed in `/var/mobile/Media/PocketMine-MP/`.