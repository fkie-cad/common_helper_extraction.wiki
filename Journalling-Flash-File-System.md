# [Journalling Flash File System](https://en.wikipedia.org/wiki/UBIFS) (UBIFS):
- Magic String: 19 85 (BE) | 85 19 (LE)
- Block Size:
  Defined in Node Header
- Identification: RegEx  
    `19 85` | `85 19`  

## Structure:
JFFS2's structure is similar to UBIFS overall structure. It also consists of
small dedicated nodes. The main difference is that the garbage collector moves
the unused space to the end of the image.

[2 Byte] Magic String, indicating LE or BE   
[2 Byte] Node type  
[4 Byte] Node Size  
[4 Byte] Node header CRC  
Rest: Data  
