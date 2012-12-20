This Tutorial will explain how to Set Up the MCPE PHP Server in Windows, but you can run it manually from the Step 2
_Made by Saber Mage_

## Requirements
* [PHP](http://php.net/downloads.php) >= 5.3.3
 * _PHP 5.4.x is recommended_
* [Socket](http://php.net/manual/en/sockets.installation.php) extension enabled _(by default)_
* [SQLite3](http://php.net/manual/en/sqlite3.installation.php) extension enabled _(by default)_
* [cURL](http://php.net/manual/en/curl.installation.php) extension enabled
* PHP binary directory in the PATH/$PATH env. variable _(if you want to use the async I/O feature)_

If you've everything listed above, you can jump to Step 2

## Step 1
* Download the [MCPE PHP Automatic Installer](http://dl.dropbox.com/u/3030630/MCPE-PHP-Installer.zip) _([mirror](http://www.mediafire.com/?xyqscuebyc8ece4))_
* Extract where do you want, and run "install.cmd" doble-clicking it.
* It will install PHP dependencies and download the latest server source from Github

## Step 2
* Run "start.cmd", or start "server.php" and "input.php" in different windows
* The server starts and creates all default files
* Close it typing "stop" in the Console

## Step 3
* Edit the server.properties to suit your needs


## Step Extra
* If you want to update the server, you can run again "install.cmd" and it will be updated.