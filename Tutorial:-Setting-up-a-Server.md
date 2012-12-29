This Tutorial will explain how to Set Up the MCPE PHP Server in Windows, but you can run it manually from the Step 2

## Requirements _(skip these if you're using the Automatic Installer)_
* [PHP](http://php.net/downloads.php) >= 5.3.3
 * _PHP 5.4.x is recommended_
* [Socket](http://php.net/manual/en/sockets.installation.php) extension enabled _(by default)_
* [SQLite3](http://php.net/manual/en/sqlite3.installation.php) extension enabled _(by default)_
* [cURL](http://php.net/manual/en/curl.installation.php) extension enabled
* [pthreads](https://github.com/krakjoe/pthreads) extension enabled
* PHP binary directory in the PATH/$PATH env. variable _(if you want to use the async I/O feature)_

If you've everything listed above, you can jump to Step 2

## Step 1
* Download the __PocketMine-MP Installer__ (click links below to download)
 * [Self-extracting EXE](http://dl.dropbox.com/u/3030630/PocketMine-MP_Installer.exe) _[[mirror](http://www.mediafire.com/?hwq3pra43731xsc)]_ 19.8MB
 * [zip version](http://dl.dropbox.com/u/3030630/PocketMine-MP_Installer.zip) 26.1MB
* Extract where do you want, and run __"install.cmd"__ doble-clicking it.
* It will install PHP dependencies and download the latest server source from Github

## Step 2
* Run __"start.cmd"__, or start _"server.php"_ and _"input.php"_ in different windows
* The server starts and creates all default files
* Close it typing _"stop"_ in the Console

## Step 3
* Edit the server.properties to suit your needs


## Step Extra
* If you want to update the server, you can run __"update.cmd"__ (or _"install.cmd"_) and it will be updated with the latest version.