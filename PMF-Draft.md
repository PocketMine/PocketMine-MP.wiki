## PocketMine Format v1 _(.pmf)_

* The content of the file has 2 sections (each one with multiple fields)
 * _Header_ (General information, data type and length)
 * _Data_ (Real usable data)
* If a binary type has a <sup>LE</sup> after it, it means that it's _[Little Endian](http://en.wikipedia.org/wiki/Endianness)_

### Header
* `PMF` header
* __byte__ _version_: The parser version to use, currently `0x01`
* __byte__ _type_: Data type
 * `0x00` => World
 * `0x01` => Plugin

#### World Data `0x00`
* This World Data format is based on the [Anvil format](http://www.minecraftwiki.net/wiki/Anvil_file_format), mixed with the [Pocket format](http://www.minecraftwiki.net/wiki/Pocket_Edition_level_format) to allow faster network chunk sending, less disk usage and compression. 

* __byte__ _format version_: `0x00`
* __string__ _name_: The name of the world
* __integer__ _seed_: Seed used to generate the world
* __integer__ _time_: Actual time in the world
* __float__ _spawnX_: Spawn point X coord
* __float__ _spawnY_: Spawn point Y coord
* __float__ _spawnZ_: Spawn point Z coord
* __unsigned short__ _width_: `256` Must be divisible by 16
* __unsigned byte__ _height_: `128` Must be divisible by 16
* __byte array__ _extra_: This field follows a custom structure, compressed using zlib Deflate
 * __unsigned short__ _length_: Length of the data
 * __data__: Custom fields using the _string_ + _byte array_ (using ushorts for length) format
* __byte array__ _payload_: The real world data, with a Location Header and then block data. Compressed using zlib Deflate

##### Location Table
* It is composed of sequential Chunk Columns information. The number of sections it's `(width / 16) ^ 2`

* __unsigned byte__ _X_: Chunk X (real X floored to the nearest 16 multiple)
* __unsigned byte__ _Z_: Chunk Z
* __unsigned integer__ _offset_: Chunk data start offset
* __16 bit field__ _bitmap_: Specifies which sections are not empty in this chunk


##### World Payload



#### Plugin Data `0x01`
* __byte__ _format version_: Currently `0x00`
* __string__ _name_
* __string__ _version_
* __string__ _author_
* __short__ _API version__
* __string__ _class_: Main class to load the plugin
* __string__ _identifier_: The Plugin Repository identifier (checking updates)
* __byte array__ _extra_: This field follows a custom structure, compressed using zlib Deflate
 * __unsigned short__ _length_: Length of the data
 * __data__: Custom fields using the _string_ + _byte array_ format
* __byte array__ _code_: cleaned up code, compressed using zlib Deflate