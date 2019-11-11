# [Yet Another File System](https://en.wikipedia.org/wiki/YAFFS) (YAFFS):
- Magic String: *None*
- Block Size: 2112 Byte  
  2048 Byte Header + 64 Byte Tail
- Identification: RegEx  
    `FF FF [255 Byte (00 - 7F)] FF FF FF`  
    Two bytes set to 0xFF followed by a 255 byte field containing only valid
    Ascii Chars, followed by 3 bytes set to 0xFF

## Structure:
YAFFS nodes are distinguished by different sections. A complete node has 2112
Bytes and consists of 2 sections: *Header* / *Data* (2048 Byte) and *Tail* (64 Byte).
The leading section describes the type of node:  
- *Head*-Node  
- *Data*-Node   

*Head*-Nodes may introduce a *Data*-Node, so there can't be a *Data*-Node without
a corresponding *Head*-Node.  
The *Head* describes the object stored in the filesystem. At the given time we've
seen **Files** and **Directories**. Files consists of a Head- and a Data-Node, whereas
directories only use a Head-Node.

### Head (2048 Byte):
[4 Byte] Objects Type (1: File, 3: Directory)
[4 Byte]  
[2 Byte] FF FF  
[255 Byte] Name of object (Ascii)  
[3 Byte] FF FF FF  
[4 Byte] Fileinformation  
[4 Byte] User Id  
[4 Byte] Group Id  
[4 Byte] Access time  
[4 Byte] Modification time  
[4 Byte] File information change time  
[4 Byte] Filesize  
Rest: FF  

### Tail (64 Byte):
[2 Byte] FF FF (Should be dirty flags. Everything except FF FF is flagged)  
[6 Byte]  
[1 Byte]  
[1 Byte] Node-Id (indicates affiliation of head and data node)  
[4 Byte] Node-Index (Incremented in each affiliated data block)  
[4 Byte] Data-Node: Data Size | Head-Node: 00 00 FF FF  
[1 Byte] ECC  
[3 Byte] FF FF FF  
[4 Byte] Head: 00 00 00 03 | Head -> Directory: 00 00 00 04 | Data: 00 00 00 07  
If the header indicates a directory the last 4 bytes appear to be doubled (Needs confirmation).  
Else: [3 Byte] FF FF FF  
[1 Byte] ECC (?)  
Rest: FF  

### Data (2048 Byte):
[(Filesize) Byte] Content  
Rest: FF
