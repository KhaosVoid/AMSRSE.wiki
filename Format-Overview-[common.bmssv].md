## File Format:
| Name             | Value                 |
| ----------------:|:--------------------- |
| Number of Blocks | 0x04 Int32 Big Endian |
| Block            | 0x??                  |

## Block Format:
| Name             | Value                 |
| ----------------:|:--------------------- |
| Number of Chunks | 0x04 Int32 Big Endian |
| Chunk            | 0x??                  |

## Chunk Format (Block ID):
| Name             | Value                 |
| ----------------:|:--------------------- |
| Chunk ID         | 0x04                  |
| Data Type        | 0x01                  |
| Chunk Data       | 0x04                  |

## Chunk Format (UInt8Array)
| Name         | Length | Data Type    |
| ------------:|:------:|:------------:|
| Chunk ID     | 0x04   | ```byte[]``` |
| Data Type    | 0x01   | ```byte```   |
| Array Length | 0x04   | ```UInt32``` |
| Chunk Data   | 0x??   | ```byte[]``` |