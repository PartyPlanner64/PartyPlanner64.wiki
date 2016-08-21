RAM is obviously somewhat fluid as the game changes states, but there is a common structure to it over time and some key regions to understand.

## Mario Party 1 (Unmodified) RAM Layout

| Region                    | Description              |
| :------------------------ | :----------------------- |
| `0x80000000 - 0x8011FFFF` | ASM                      |
| `0x80120000 - 0x8013FFFF` | Temporary per-scene heap |
| `0x80140000 - 0x802DFFFF` | Permanent heap           |
| `0x802E0000 - 0x803FFFFF` | Audio                    |

The temporary heap is destroyed with each scene transition, and is relatively small (until PP64 meddles with it). The permanent heap is much larger and is only instantiated when the game boots.

Both are implemented as a doubly-linked list structure that expands and shrinks.
