#### Choose your OS and follow the instructions to get started.

* [Windows](#windows)
* [Linux](#linux) / [Raspberry Pi](#rpi)
* [Mac](#mac)
* [Android](#android)

When you successfully installed the server check the [documentation](Documentation) for more information.

<a id="windows"/>
## Instructions for ![](http://www.pocketmine.net/windows-icon.png) Windows
### Step 1
* Download and run the __PocketMine-MP Auto Installer__
 * [Vista or newer](https://github.com/PocketMine/PocketMine-MP/releases/download/Alpha_1.3.3/pocketmine-mp_installer_alpha_1.3.3.exe)
 * [XP](http://sourceforge.net/projects/pocketmine/files/windows/PocketMine-MP_Installer_0.8.exe/download) (The installer installs an old version of PocketMine-MP. You need to [manually update](Updating-the-server) to the latest version)

### Step 2
* Run __"start.cmd"__, or start _"PocketMine-MP.php"_
* Close it typing _"stop"_ in the Console
* Edit the [server.properties](server-properties) to suit your needs

<a id="linux"/><a id="rpi"/>
## Instructions for ![](http://www.pocketmine.net/linux-icon.png) Linux / ![](http://www.pocketmine.net/raspberry-icon.png) Raspberry Pi
### Step 0 - Dependencies

__There are pre-built binaries for the Raspberry Pi using Raspbian. Download the latest [PHP_5.X.X_Raspbian_hard.tar](https://sourceforge.net/projects/pocketmine/files/builds/)__

* You'll have to install `gcc`, `make`, `automake`, `libtool`, `autoconf` and `m4`. If you want to compile from x86_64, you may have to install `gcc-multilib`. If you've issues during the extraction of GMP, install `bzip2`.

* __![](http://shoghicp.github.com/PocketMine-MP/debian-icon.png) Debian__ _(Ubuntu, Linux Mint, Raspbian and [others](http://en.wikipedia.org/wiki/List_of_distributions_based_on_Debian#Debian-based))_ users can install these dependencies running this as __root__: `apt-get -f -y install && apt-get -y install m4 automake autoconf make gcc libtool`

### Step 1
* Download the [Automatic Installer](https://sourceforge.net/projects/pocketmine/files/linux/)
* Then, chmod it to 0755 `chmod 0755 PocketMine-MP_Installer_Alpha_1.3.3.sh`
* Run it on the console `./PocketMine-MP_Installer_Alpha_1.3.3.sh`
* The script will install everything into a folder, without affecting your current installation.
* Wait until the script downloads, compiles and installs everything.

### Step 2
* Run `./start.sh`
* The server starts and creates all default files
* Close it typing _"stop"_ in the Console
* Edit the [server.properties](server-properties) to suit your needs

<a id="mac"/>
## Instructions for ![](http://www.pocketmine.net/apple-icon.png) Mac

A better tutorial for Mac has been made by _Sam Damon_, and its available in his blog:
* [Setting up a PocketMine-MP Server on Mac](http://samdamonsblog.wordpress.com/minecraft/pocketmine-mp/)

### Step 0
* You can use pre-built binaries. Download the latest _[PHP5.X.X_x86_MacOS.tar](https://sourceforge.net/projects/pocketmine/files/builds/)_ and skip to __Step 3__

### Step 1
* Install [MacPorts](http://www.macports.org/) by using the [PKG Installer](http://www.macports.org/install.php#pkg) for MacPorts(Recommended)
* Use alternative methods to install MacPorts(Advanced)

### Step 2
* Open the __[Terminal](http://www.ehow.com/how_8308841_open-macbook-terminal.html)__
* Install these packages using MacPorts: `wget` `gcc` `make` `automake` `autoconf` `m4` `libtool`
* Install a packet using `sudo port install PACKAGE`

### Step 3
* Download the [Automatic Installer](https://sourceforge.net/projects/pocketmine/files/linux/)
* Then, chmod it to 0755 `chmod 0755 PocketMine-MP_Installer_Alpha_1.3.3.sh`
* If you're using pre-built binaries:
 * Place the _.tar_ contents on the PocketMine directory.
 * Run the installer with `-u`, example: `./PocketMine-MP_Installer_0.XX -u`
 * That will download PocketMine-MP
* If not:
 * Run the installer on the console
 * That should download PocketMine, compile PHP 5 and configure it to run.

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
* Download the latest [PHP_5.X.X_Android.tar](https://sourceforge.net/projects/pocketmine/files/builds/) and extract it into the folder where you placed PocketMine-MP. The _bin/_ folder should be where _PocketMine-MP.php_ is.

### Step 3
* Create a folder in your Android device under _/data/local_ being root.
* Copy the PocketMine-MP folder from your computer to that folder you've just created in your Android device.

### Step 4
* Open the Terminal and go to that directory. Do `chmod 0755 bin/php`
* Run `bin/php PocketMine-MP.php` in that folder from the terminal. The server should start. You can't use the start.sh script unless you modify it.