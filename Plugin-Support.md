PocketMine-MP has a PluginAPI than enables developers to write __Plugins__ for the server. These plugins use PHP as its programming language, and have access to all the API's, or the Server methods itself (not recommended).
_These plugins are loaded after the server starts._


[How to install plugins (video)](http://www.youtube.com/watch?v=Jl0RFGBY2D0)

###[Plugin Repository](http://shoghicp.github.com/PocketMine-MP/plugins.html)

[Plugin Examples](Plugin-Examples)

# A plugin Structure
```
<?php

/*
__PocketMine Plugin__
name=ExamplePlugin
version=0.0.1
author=shoghicp
class=ExamplePlugin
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

## Header
```
/*
__PocketMine Plugin__
name=ExamplePlugin
version=0.0.1
author=shoghicp
class=ExamplePlugin
*/
```
The header is required. Here you'll define plugin information and loading procedure.
### name
* _Required_
* The name of the plugin, can contain spaces.

### version
* _Required_
* Version number

### author
* _Required_
* The author of the plugin

### class
* _Required_
* Class Name that is used to init the Plugin

### api
* _Optional_, default _true_
* If false, the Plugin API will pass you as the second parameter to the constructor the Server object. This is discouraged, and will be warned at load time.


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