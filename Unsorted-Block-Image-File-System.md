# [Unsorted Block Image File System](https://en.wikipedia.org/wiki/UBIFS) (UBIFS):
- Magic String: 31 18 10 06
- Block Size: < 4096
  Defined in Node Header
- Identification: RegEx  
    `31 18 10 06`  

## UBI
The underlying superstructure of UBIFS is UBI. UBI manages (among other things)
the handling of **erase blocks**. These erase blocks seem to be the source of the
fill between the nodes. But we cannot be sure about this, hence the technical
documentation states, there must be a 128 Byte header introducing the erase
block.

## MTD
Memory Technology Devices provides an abstraction layer to ensure block device
functionality and thus will not discussed in this scope.

## Structure:
An UBIFS is structured as binary tree, the top node always contains the superblock
located at the start of the image. This superblock stores configuration information
for the entire filesystem.  
Between each node is space filled by FF bytes. According to technical documents
space is used by garbage collector to move data.The fill is always padded to a
multiple of 8.  



[4 Byte LE] 31 18 10 06 (Magic String)  
[4 Byte LE] CRC  
[8 Byte LE] Sequence Number  
[4 Byte LE] Node length  
[1 Byte] Node Type  
[1 Byte] Group Type  
[2 Byte] Padding  
