Outlines the overall format for the file, block, and chunk structure.

See also:
* [Known Data Types](https://github.com/KhaosVoid/AMSRSE/wiki/Known-Data-Types)
* [Known Block IDs](https://github.com/KhaosVoid/AMSRSE/wiki/Known-Block-IDs)
* [Known Chunk IDs](https://github.com/KhaosVoid/AMSRSE/wiki/Known-Chunk-IDs)

## File Format:
| Name             | Length     | Data Type    |
|:---------------- |:----------:|:------------:|
| Number of Blocks | ```0x04``` | ```UInt32``` |
| Block            | ```0x??``` | ```byte[]``` |

## Block Format:
| Name             | Length     | Data Type    |
|:---------------- |:----------:|:------------:|
| Number of Chunks | ```0x04``` | ```UInt32``` |
| Chunk            | ```0x??``` | ```byte[]``` |

## Chunk Formats
### Block ID
| Name       | Length     | Data Type    |
|:-----------|:----------:|:------------:|
| Chunk ID   | ```0x04``` | ```byte[]``` |
| Data Type  | ```0x01``` | ```byte```   |
| Chunk Data | ```0x04``` | ```byte[]``` |

### UInt8
| Name       | Length     | Data Type    |
|:-----------|:----------:|:------------:|
| Chunk ID   | ```0x04``` | ```byte[]``` |
| Data Type  | ```0x01``` | ```byte```   |
| Chunk Data | ```0x04``` | ```byte```   |

### UInt8[]
| Name         | Length     | Data Type    |
| ------------:|:----------:|:------------:|
| Chunk ID     | ```0x04``` | ```byte[]``` |
| Data Type    | ```0x01``` | ```byte```   |
| Array Length | ```0x04``` | ```UInt32``` |
| Chunk Data   | ```0x??``` | ```byte[]``` |

### UInt32
| Name       | Length     | Data Type    |
|:-----------|:----------:|:------------:|
| Chunk ID   | ```0x04``` | ```byte[]``` |
| Data Type  | ```0x01``` | ```byte```   |
| Chunk Data | ```0x04``` | ```UInt32``` |

### Float32
| Name       | Length     | Data Type    |
|:-----------|:----------:|:------------:|
| Chunk ID   | ```0x04``` | ```byte[]``` |
| Data Type  | ```0x01``` | ```byte```   |
| Chunk Data | ```0x04``` | ```float```  |

### String Chunk
| Name       | Length     | Data Type    |
|:-----------|:----------:|:------------:|
| Chunk ID   | ```0x04``` | ```byte[]``` |
| Data Type  | ```0x01``` | ```byte```   |
| Chunk Data | ```0x??``` | ```string``` |

NOTE: The string is null terminated.