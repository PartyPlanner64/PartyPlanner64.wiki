The **MTNX** file format is suspected to be related to models or textures. As such, PartyPlanner64 does not (currently) need to interpret this format, and it remains largely a mystery.

This file format is found exclusively in the main filesystem, both compressed and decompressed, suggesting it sometimes has frequent use and needs fast read performance.

| Offset   | Description |
| :------- | :---------- |
| `0x0`    | `"MTNX"` magic |
| `0x4`    | `u32 unknown` |
| `0x8`    | `u16 unknown` |
| `0xA`    | `u16 unknown` |
| `0xC`    | `u32 unknown_offsets[]` |
