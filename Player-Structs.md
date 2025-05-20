The Mario Party games internally have a struct that holds data about each player. Since the game frequently reads into these structs, some notes are kept here about them.

## Mario Party 1

## Mario Party 2
```
typedef struct {
/* 0x00 */ char unk_00; //unused?
/* 0x01 */ cpu_difficulty;
/* 0x02 */ cpu_difficulty2; //copied from 0x01 for some reason..?
/* 0x03 */ controller_port;
/* 0x04 */ u8 characterID;
/* 0x05 */ char padding_05
/* 0x06 */ s16 flags;
/* 0x08 */ s16 coins;
/* 0x0A */ s16 extra_coins_collected_during_minigame;
/* 0x0C */ s16 minigameCoinsWon; //coins won on current minigame, also stores battle placement briefly
/* 0x0E */ s16 stars;
/* 0x10 */ s16 cur_chain_index;
/* 0x12 */ s16 cur_space_index;
/* 0x14 */ s16 next_chain_index;
/* 0x16 */ s16 next_space_index;
/* 0x18 */ char unk_18;
/* 0x19 */ s8 item;
/* 0x1A */ s8 turn_status;
/* 0x1B */ s8 player_space_color; (color for minigame dividing)
/* 0x1C */ char unk_1C[0x0C];
/* 0x28 */ s16 minigame_coins_collected;
/* 0x2A */ s16 coinPeak; //used for coin star
/* 0x2C */ u8 happening_spaces_landed_on;
/* 0x2D */ u8 red_spaces_landed_on;
/* 0x2E */ u8 blue_spaces_landed_on;
/* 0x2F */ u8 chance_spaces_landed_on;
/* 0x30 */ u8 bowser_spaces_landed_on;
/* 0x31 */ u8 battle_spaces_landed_on;
/* 0x32 */ u8 item_spaces_landed_on;
/* 0x33 */ u8 bank_spaces_landed_on;
} playerMain; //sizeof 0x34
```

## Mario Party 3

| Offset      | Description |
| ----------- | ----------- |
| `0`         | `u8`       |
| `1`         | `u8` CPU difficulty  |
| `2`         | `u8` Player controller number |
| `3`         | `u8` Character |
| `4`         | `u8` Flags? `value & 1 == Player is CPU` |
| `10 (0x0A)` | `u16` Coin count |
| `14 (0x0E)` | `u8` Star count |
| `15 (0x0F)` | `u8` Current chain index |
| `16 (0x10)` | `u8` Current space index |
| `17 (0x11)` | `u8` Next chain index |
| `18 (0x12)` | `u8` Next space index |
| `19 (0x13)` | `u8` (chain index?)  |
| `20 (0x14)` | `u8` (space index?)  |
| `21 (0x15)` | `u8` Previous chain index   |
| `22 (0x16)` | `u8` Previous space index  |
| `23 (0x17)` | `u8` Flags  |
| `24 (0x18)` | `u8` Item 1  |
| `25 (0x19)` | `u8` Item 2  |
| `26 (0x1A)` | `u8` Item 3  |
| `36 (0x24)` | `u32`  |