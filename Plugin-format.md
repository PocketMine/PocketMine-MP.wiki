PocketMine-MP has a PluginAPI than enables developers to write __Plugins__ for the server. These plugins use PHP as its programming language, and have access to all the API's, or the Server methods itself (not recommended).
_These plugins are loaded after the server starts._

* [Header](#header)
* [Main Class](#mainclass)
* [Example structure](#example)


<a id="header"/>
## Header
```
/*
__PocketMine Plugin__
name=ExamplePlugin
version=0.0.1
description=Example plugin
author=shoghicp
class=ExamplePlugin
apiversion=7
*/
```
The header is required. Here you'll define plugin information and loading procedure.

| Field | Description |
| :--- | :---|
|name|The name of the plugin|
|version|Version number|
|description|Describes your plugin|
|author|The author of the plugin|
|class|Class Name that is used to init the Plugin|
|apiversion|The api version that works with the plugin (Example: `9` `8,9`)|

You can find the current API version in `src/config.php`.<br>
Example: `define("CURRENT_API_VERSION", 9);`

<a id="mainclass"/>
## Main Class
```
class ExamplePlugin implements Plugin{
	private $api;
	public function __construct(ServerAPI $api, $server = false){
		$this->api = $api;
	}
	
	public function init(){
		$this->api->console->register("example", "Example command", array($this, "handleCommand"));
	}
	
	public function __destruct(){
	
	}
	
	public function handleCommand($cmd, $arg){
		switch($cmd){
			case "example":
				console("EXAMPLE!!!");
				break;
		}
	}

}
```
The Main class is used to init the Plugin, and it's specified in the header. The class should implement the Plugin Interface

<a id="example"/>
# Example plugin structure
```
<?php

/*
__PocketMine Plugin__
name=ExamplePlugin
version=0.0.1
author=shoghicp
class=ExamplePlugin
apiversion=7
*/

class ExamplePlugin implements Plugin{
	private $api;
	public function __construct(ServerAPI $api, $server = false){
		$this->api = $api;
	}
	
	public function init(){
		$this->api->console->register("example", "Example command", array($this, "handleCommand"));
	}
	
	public function __destruct(){
	
	}
	
	public function handleCommand($cmd, $arg){
		switch($cmd){
			case "example":
				console("EXAMPLE!!!");
				break;
		}
	}

}
```