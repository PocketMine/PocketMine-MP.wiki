## [Alpha_1.2.1](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.2)
* [PMF Format](https://github.com/shoghicp/PocketMine-MP/wiki/PMF-Draft)
* Dynamic Map Loading
* Separated gamemode by Player (only usable by plugins)
* Send buffer
* Better NACK handling
* Chests & Drop inventory changes
* Quartz Blocks not getting placed
* Usernames are now checked properly, case-insensitive (update your whitelist)
* /sudo command
* Dynamic Window Title

## [Alpha_1.2](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.2)
* [Check the entire list](https://github.com/shoghicp/PocketMine-MP/issues/78)
* Block API rewrite
* Permission system
* Big improvements in chunk sending
* Block and Items properties, and the ability to be spawned via its name
* Fall Damage
* Plant Growth
* Chests
* Mob Drops

## [Alpha_1.1.1](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.1.1)
* Nametags
* Adventure Mode

## [Alpha_1.1](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.1)
* [Check the entire list](https://github.com/shoghicp/PocketMine-MP/issues/57)
* __0.6.0 update__
* Signs
* Armor
* Eating
* Entity & Tile Entity saving
* Entity Gravity
* Entity Metadata
* Item Despawn (5 minutes)
* Void damage
* Burning damage
* New types of blocks
* New placement rules for stairs & slabs

## [Alpha_1.0.8](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.0.8)
* Multiple memory leaks fixed
* Lava, fire, cactus, drowing and suffocation damage
* Fixed item restoration duplication bug
* Kill messages
* Bonemeal grows tall grass and flowers on grass

## [Alpha_1.0.7](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.0.7)
* _Released due to changes in the pthreads extension_
* __Use the latest installer with this release! [link](http://www.pocketmine.org/)__
* Multiple Config Formats class
* ANSI Color Codes support
* Ban API
* Chat API #51
* Chunk Corruption #66
* Inventory partial check
* Partial Inventory Saving (only picked blocks)
* Correct time sending #64 #65
* #62 Division by zero
* Correct lateral slab placement
* Fixed When placing a block in a slab, it becomes a double one (only stone)
* Generated trees now look more normal
* Player jerking fixed

## [Alpha_1.0.6](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.0.6)
* Correct blocks with metadata drop
* Placing blocks where an Entity is #39
* Doble Doors #53
* Chat API #51
* Optional online players broadcast #48
* Event repetition loop #24
* More API events #37
* Player Disconnect memory leak #45 #55
* Unfreed handlers and events responses memory leak
* Unfreed actions memory leak
* Linux Compile script without root
* Correct entity despawning
* Fall Damage fix
* UPnP Port Forwarding
* Console parameters
* Error dump on server crash
* Added Iron Doors

## [Alpha_1.0.5](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.0.5)
* Added version numeration & parsing
* Fixed item spawning
* Fixed server crash at player death
* Code cleanup
* Entities events now returns an Entity Object

## [Alpha_1.0.4](https://github.com/shoghicp/PocketMine-MP/tree/Alpha_1.0.4)
* Item pickup
* /give command
* Improved world compression
* Fixed client internal ID typo
* Fixed sapling/flower placing

## Alpha_1.0.3
* Commit _[ab0abfab1c](../commit/ab0abfab1c4c1e667aec0b3c985d0382eaa2bffa)_
* Added install scripts for linux
* World compression
* Updated triggers to handle or dhandle API method (easier Plugin hooking)
* Console API alias() method
* Player hand distance check
* "Fixed" MC protocol
* Complete Console async I/O
* More trees
* Fixed fopen() error
* Fixed block placing bugs

## Alpha_1.0.2
* Commit _[cacf14df81](../commit/cacf14df814313b8c29fd742c21377ffd1a5d4ca)_
* Updated directory structure
* Fixed a few bugs

## Alpha_1.0.1
* Commit _[a7cc37ead6](../commit/a7cc37ead6c73c75b14357b82d84e0009cbd009f)_
* Fixed [#18](../issues/18) plugins not getting loaded
* Tree growing

## Alpha_1.0
* Commit _[be78530175](../commit/be7853017506cdf9bf30d5c2738d34219c1188ec)_
* Full Creative
* Plugin API
* Update channels