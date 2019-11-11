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