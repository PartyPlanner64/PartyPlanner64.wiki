A variety of file assets are stored in the **main filesystem**, the primary contiguous storage structure in the ROM.

## Overview

The main filesystem is composed of directories and files. The directories tend to correspond to certain Mini-Games and generally group related assets.

The types of files present vary greatly. The most common types tend to be image packs, FORM, and MTNX. Board definitions and HVQ files are also present.

Run-length compression is a unique feature of this filesystem, and each game release added a unique twist to the compression techniques used.

All of the following structures should be aligned on 16 bits.

There are 1-2 references to the start of the filesystem, so it is reasonably easy to relocate the entire structure; there are no known violations of this abstraction barrier.

### Directory Table

The filesystem begins with a **directory table** of offsets that point to the start of each directory.

| Offset         | Description    |
| :------------- | :------------- |
| `0x0`          | `u32 directory_count` |
| `0x4`          | `u32 offsets[directory_count]` |

### File Table

Each directory begins with a **file table** with essentially the same structure as the directory table, although the offsets point to file entries rather than another table.

| Offset         | Description    |
| :------------- | :------------- |
| `0x0`          | `u32 file_count` |
| `0x4`          | `u32 offsets[file_count]` |

### File entry

Each **file entry** is essentially a small header plus the file contents.

| Offset         | Description    |
| :------------- | :------------- |
| `0x0`          | `u32 decompressed_size` |
| `0x4`          | `u32 compression_type` |
| `0x8`          | `u8 file_contents[at most decompressed_size]` |

There are a total of 4 possible values for `compression_type` in the main filesystem.

| Value | Description |
| :---- | :---------- |
| `0` | Not compressed      |
| `1` | Compression type 1 (All Games)      |
| `2` | Compression type 2 (Mario Party 2 - 3) |
| `4` | Compression type 4 (Mario Party 3)     |
| `5` | Compression type 5 (Mario Party 3)     |

Mario Party 1 had a single type of compression, and the next two releases each added a new algorithm option without abandoning the existing ones.
