Compared to the main filesystem and the HVQ filesystem, the **strings filesystem** is not as complicated. It is simply an offset table listing all the strings used in the game.

# Mario Party 1 - 2

## Structure

The structure of the offset table is as follows:

| Offset | Description |
| :------------- | :------------- |
| `0x0` | `u32 string_count`      |
| `0x4` | `u32 string_offsets[string_count]` |

Following the table is the contiguous blob of strings that the offsets reference. Each string is preceeded by a `u16 string_length`, and like in C, the strings end with a null byte (excluded from the length). The strings are aligned by 16 bits, so there may be two null bytes at times.

# Mario Party 3

The strings have an added twist of compression in Mario Party 3. It seems that the strings filesystem in 3 is now much more similar to the Main filesystem. It includes compression and the concept of directories, although the directories don't have their own table but rather what appears to be string offset info.

Multiple string tables are also included for different languages, even in the US release.

## Structure

| Offset | Description |
| :------------- | :------------- |
| `0x0` | `u32 dir_count`      |
| `0x4` | `u32 dir_offsets[dir_count]` |
