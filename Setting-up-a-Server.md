***

__This tutorial will guide you through the PocketMine-MP installation steps for Windows, Mac and Linux__
#### [Editing the server.properties](https://github.com/shoghicp/PocketMine-MP/wiki/server.properties)
#### [How to Update the Server](#update)


**<span style="color:red;">Notify [@PocketMine](https://twitter.com/PocketMine) if any file is down.</span>**


## Requirements __(skip these if you're using the Automatic Installer)__
* [PHP](http://php.net/downloads.php) >= 5.4.0
* [Socket](http://php.net/manual/en/sockets.installation.php) extension enabled _(by default)_
* [SQLite3](http://php.net/manual/en/sqlite3.installation.php) extension enabled _(by default)_
* [cURL](http://php.net/manual/en/curl.installation.php) extension enabled
* [pthreads](https://github.com/krakjoe/pthreads) extension enabled
* [GMP](http://php.net/manual/en/gmp.installation.php) extension enabled
* [Zlib](http://php.net/manual/en/zlib.installation.php) extension enabled

## ![](http://shoghicp.github.com/PocketMine-MP/windows-icon.png) Windows
### Step 1
* Download the __PocketMine-MP Auto Installer__
 * [Latest](http://www.pocketmine.org/)
 * [Direct Link](http://www.pocketmine.org/get/windows/PocketMine-MP_Installer_0.7.exe)
* It will install PHP dependencies and download the latest server source from Github

### Step 2
* Run __"start.cmd"__, or start _"PocketMine-MP.php"_
* Close it typing _"stop"_ in the Console
* Edit the server.properties to suit your needs
* Close it typing _"stop"_ in the Console


***

## ![](http://shoghicp.github.com/PocketMine-MP/apple-icon.png) Mac

### Step 1
* Install [MacPorts](http://www.macports.org/) by using the [PKG Installer](http://www.macports.org/install.php#pkg) for MacPorts(Recommended)
* Use alternative methods to install MacPorts(Advanced)

### Step 2
* Open the __[Terminal](http://www.ehow.com/how_8308841_open-macbook-terminal.html)__
* Install these packages using MacPorts: `wget` `gcc` `make` `automake` `autoconf` `m4` `libtool`
* Install a packet using `sudo port install PACKAGE`

### Step 3
* Do `wget http://www.pocketmine.org/get/linux/PocketMine-MP_Installer_0.6.sh -O PocketMine-MP_Installer.sh`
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
* You'll have to install `gcc`, `make`, `automake`, `libtool`, `autoconf` and `m4`. If you want to compile from x86_64, you may have to install `gcc-multilib`. If you've issues during the extraction of GMP, install `bzip2`.

* __![](http://shoghicp.github.com/PocketMine-MP/debian-icon.png) Debian__ _(Ubuntu, Linux Mint, Raspbian and [others](http://en.wikipedia.org/wiki/List_of_distributions_based_on_Debian#Debian-based))_ users can install these dependencies running this as __root__: `apt-get -f -y install && apt-get -y install m4 automake autoconf make gcc libtool`

### Step 1
* Download the Linux Automated Installer to the folder you want to install it.
 * [PocketMine-MP_Installer.sh](http://www.pocketmine.org/get/linux/PocketMine-MP_Installer_0.6.sh)
 * `wget http://www.pocketmine.org/get/linux/PocketMine-MP_Installer_0.6.sh -O PocketMine-MP_Installer.sh`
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


***


# <a id=update></a> How to Update the Server
* New versions of the server get released, and you'll have to update.

* If you are using the Auto Installer for Linux/Mac, you can use the flag `-u` so it does not recompile PHP again, updating only server files. Like `./<INSTALLER_NAME>.sh -u`


### Step 0 _(optional)_
* Make a backup of your files

### Step 1
* Delete the folder __"src"__.
* This will ensure you get all the files correctly

### Step 2
* [Download the new version](http://www.pocketmine.org/)

### Step 3
* Extract the downloaded file and __overwrite__ all the files (no settings or data will be modified)

### Step 4
* Run the server to ensure it works correctly
* It's also recommended to re-download or re-compile the PHP Installer that comes with PocketMine, it's updated frequently