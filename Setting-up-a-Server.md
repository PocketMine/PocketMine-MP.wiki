***

__This tutorial will guide you through the PocketMine-MP installation steps for Windows, Mac and Linux__

## Requirements __(skip these if you're using the Automatic Installer)__
* [PHP](http://php.net/downloads.php) >= 5.3.3
 * _PHP 5.4.x is recommended_
* [Socket](http://php.net/manual/en/sockets.installation.php) extension enabled _(by default)_
* [SQLite3](http://php.net/manual/en/sqlite3.installation.php) extension enabled _(by default)_
* [cURL](http://php.net/manual/en/curl.installation.php) extension enabled
* [pthreads](https://github.com/krakjoe/pthreads) extension enabled
* PHP binary directory in the PATH/$PATH env. variable _(if you want to use the async I/O feature)_
* Recommended: _[GMP](http://php.net/manual/en/gmp.installation.php) extension enabled_

## ![](http://shoghicp.github.com/PocketMine-MP/windows-icon.png) Windows
### Step 1
* Download the __PocketMine-MP Installer__ (click links below to download)
 * [Self-extracting EXE](http://shoghicp.github.com.nyud.net/PocketMine-MP/d/PocketMine-MP_Installer.exe) _[[mirror](http://www.mediafire.com/?q0bfdil1d7noner)]_ 19.4MB
 * [zip version](http://shoghicp.github.com.nyud.net/PocketMine-MP/d/PocketMine-MP_Installer.zip) 26.1MB
* Extract where do you want, and run __"install.cmd"__ doble-clicking it.
* It will install PHP dependencies and download the latest server source from Github

### Step 2
* Run __"start.cmd"__, or start _"PocketMine-MP.php"_
* Close it typing _"stop"_ in the Console
* Edit the server.properties to suit your needs
* Close it typing _"stop"_ in the Console


***

## ![](http://shoghicp.github.com/PocketMine-MP/apple-icon.png) Mac

### Step 1
* Install [MacPorts](http://www.macports.org/)

### Step 2
* Open the __Terminal__
* Install these packages using MacPorts: `wget` `gcc` `make` `automake` `autoconf` `m4`
* Install a packet using `sudo macports install PACKAGE`

### Step 3
* Do `wget http://shoghicp.github.com.nyud.net/PocketMine-MP/d/PocketMine-MP_Installer.sh -O PocketMine-MP_Installer.sh`
* Then `chmod 0755 PocketMine-MP_Installer.sh`
* After that do `./PocketMine-MP_Installer.sh`
* That should download PocketMine, compile PHP5 and configure it to run.

### Step 4
* Type `./start.sh`
* The server starts and creates all default files
* Close it typing _"stop"_ in the Console
* Edit the server.properties to suit your needs


***

## ![](http://shoghicp.github.com/PocketMine-MP/linux-icon.png) Linux

### Step 0 - Dependencies
* You'll have to install `gcc`, `make`, `automake`, `autoconf` and `m4`. If you want to compile from x86_64, you may have to install `gcc-multilib`

* __![](http://shoghicp.github.com/PocketMine-MP/debian-icon.png) Debian__ _(Ubuntu, Linux Mint, and [others](http://en.wikipedia.org/wiki/List_of_distributions_based_on_Debian#Debian-based))_ users can install these dependencies running this as __root__: `apt-get -f -y install && apt-get -y install build-essentials automake autoconf make gcc-multilib gcc`

### Step 1
* Download the Linux Automated Installer to the folder you want to install it.
 * [PocketMine-MP_Installer.sh](http://shoghicp.github.com.nyud.net/PocketMine-MP/d/PocketMine-MP_Installer.sh)
 * `wget http://shoghicp.github.com.nyud.net/PocketMine-MP/d/PocketMine-MP_Installer.sh -O PocketMine-MP_Installer.sh`
* Open the Terminal and go to that folder.

### Step 2
* chmod 0755 the installer script (`chmod 0755 PocketMine-MP_Installer.sh`)
* Run it `./PocketMine-MP_Installer.sh`
* The script will install everything into a folder, without affecting your current installation.
* Wait until the script downloads, compiles and installs everything.

### Step 3
* Run `./start.sh`
* The server starts and creates all default files
* Close it typing _"stop"_ in the Console
* Edit the server.properties to suit your needs