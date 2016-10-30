The **MTNX** file format is model animation, or "motion" data. As such, PartyPlanner64 does not (currently) need to interpret this format, and it remains undocumented.

This file format is found exclusively in the main filesystem, both compressed and decompressed.

| Offset   | Description |
| :------- | :---------- |
| `0x0`    | `"MTNX"` magic |
| `0x4`    | `u32 unknown` |
| `0x8`    | `u16 unknown` |
| `0xA`    | `u16 unknown` |
| `0xC`    | `u32 unknown_offsets[]` |
