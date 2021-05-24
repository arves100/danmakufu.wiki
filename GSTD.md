## Application
Basic skeleton of an application, this was used in both the executor and the viewer.

Reworked to get the SDL initialization and event system

**newbase:** wipe (Viewer->Qt6 main (imgui in executor?), Executor->SDL_Main, FileArchiver->qt6 main, config ->qt6 main)

## File
Generic File API implementation (includes custom files used by dhn)

### Reader/Writer
Interfaces for generic read and write (much like BitConverter in C# in a class)

**newbase:** merge somewhere or wipe

### ByteBuffer
Simple data buffer (uint8_t) that supports zlib (inflate/deflate)

**newbase:** wipe (use std::vector<uint8_t>)

### File
Basic file operations, such as creating a folder or searching a directory

- Create directory
- Delete
- Exists
- Get file size
- Open with multiple types
- Read
- Write
- Seek
- List of files inside this path
- List of directories inside this path

**newbase:** move & depends (qt apps will use Qt Native API, if bx? keep and modify, if engine? delete)

### ArchiveFileEntry

### FileArchiver 

### ArchiveFile

### FileManager 

### Recordable 

### RecordEntry

### RecordBuffer

### PropertyFile

### Compressor

### DeCompressor

### SystemValueManager