# Virtual File System (VFS)

CryptixOS supports a modular VFS that allows multiple backends (TmpFS, Ext2Fs, etc.) to coexist.

## Core Types

- `DirectoryEntry`: Tree node in VFS
- `INode`: Abstract backend node
- `Filesystem`: Backend FS (TmpFS, Ext2Fs, etc.)

## Current Backends

- `TmpFS`: Temporary RAM-backed FS
- `DevTmpFs`: 
- `Ext2Fs`: 
- `Fat32Fs`:
- `ProcFs`:  

## Example

```cpp
auto devDir = VFS::CreateDirectory(Root, "dev");
auto console = VFS::CreateFile(devDir, "console", mode);
