# VFS Pack File Structure

VFS Pack Archive format was introduced in a certain money milking gacha game. The File Structure of this format is very simple.

It is just a table of file indexes followed by a table of string for file names and the rest is a table of binary data for each files.

Header (32 bytes) is offset for each table and number of files and folders in the archive. Footer (4 bytes) is Adler32 checksum for the archive.

Everything is obviously declared as follow.

```
[ VFS Pack ]

  [ Header ] L = 0x20
  
    uint32  signature    : 50 41 43 4B 
    uint32  reserved     : A3 37 96 9E 
    uint64  numEntries   : 00 14 00 00 00 00 00 00 
    uint64  offsetString : 20 30 02 00 00 00 00 00 
    uint64  offsetData   : B2 27 04 00 00 00 00 00 
    
  [ Entry ] L = 0x1C * numEntries
  
    uint32 type          : 00 00 00 00 ( 0 = file , 1 = dir )
    uint32 flags         : 00 00 00 00 
    uint32 nameOffset    : 47 00 00 00 ( DataConfig.xml )
    uint32 nameLength    : 0E 00 00 00 
    uint32 dataSize      : 7C 01 00 00 
    uint64 dataOffset    : 00 00 00 00 00 00 00 00 
  
  [ String ] L = offsetData - offsetString
  
    wchar[] stringArray  : 62 00 6F 00 6F 00 6B 00 63 00 61 00 72 00 64 00 ...
    
  [ Data ] L = fileSize - offsetData - 0x4
  
    byte[] dataArray     : 3C 3F 78 6D 6C 20 76 65 72 73 69 6F 6E 3D 22 31 ...
    
  [ Footer ] L = 0x4
  
    uint32 checksum      : FD C6 82 98 
    
```

This is not really a good idea to pack things up because the data is not compressed and it takes a lot of system resources to build up the archive.
