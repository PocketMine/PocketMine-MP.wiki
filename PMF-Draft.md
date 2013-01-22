## PocketMine Format v1 _(.pmf)_

* The content of the file has 2 sections (each one with multiple fields)
 * _Header_ (General information, data type and length)
 * _Data_ (Real usable data)
* If a binary type has a <sup>LE</sup> after it, it means that it's _[Little Endian](http://en.wikipedia.org/wiki/Endianness)_

### Header
* __byte__ _version_: `0x01` The parser version to use
* __byte__ _type_: `0x00` Data type (`0x00` => World)
* __integer__ _length_: The length of the data

#### World Data `0x00`
* This World Data format is based on the [Anvil format](http://www.minecraftwiki.net/wiki/Anvil_file_format), mixed with the [Pocket format](http://www.minecraftwiki.net/wiki/Pocket_Edition_level_format) to allow faster network chunk sending, less disk usage and compression. 

* __string__ _name_: The name of the world
* __integer__ _seed_: Seed used to generate the world
* __integer__ _time_: Actual time in the world
* __float__ _spawnX_: Spawn point X coord
* __float__ _spawnY_: Spawn point Y coord
* __float__ _spawnZ_: Spawn point Z coord
* __unsigned short__ _width_: `256` Must be divisible by 16
* __unsigned byte__ _height_: `128` Must be divisible by 16
* __byte__ _compressed_: If _true_ (1), the _extra_ and _payload_ fields will be compressed using zlib Deflate
* __byte array__ _extra_: This field follows a custom structure
 * __unsigned integer__ _length_: Length of the data (check _compressed_ field)
 * __data__: Custom fields using the _string_ + _byte array_ (using ushorts for length) format
* __byte array__ _payload_: The real world data, with a Location Header and then block data

##### Location Table
* It is composed of sequential Chunk Columns information. The number of sections it's `(width / 16) ^ 2`

* __unsigned byte__ _X_: Chunk X (real X floored to the nearest 16 multiple)
* __unsigned byte__ _Z_: Chunk Z
* __unsigned integer__ _offset_: Chunk data start offset
* __16 bit field__ _bitmap_: Specifies which sections are not empty in this chunk


##### World Payload