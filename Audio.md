PartyPlanner64 only does the minimum to keep audio functional when shifting ROM sections around.

The audio section begins abruptly after the last HVQ file in the HVQ filesystem. There are around half a dozen sections that the game points into, though their exact purpose is unknown.

See the [audio tracks](/PartyPlanner64/PartyPlanner64/wiki/Audio-Tracks) page for the listing of songs in the game.

# File Formats

A lot of this came from studying SubDrag's [N64 Soundbank Tool](http://goldeneyevault.com/viewfile.php?id=302) source code.

## S2 Format

This is a MIDI listing table. For an example, see `0x15396A0` in Mario Party (U).

    struct S2 {
        u16 magic; // "S2"
        u16 midi_count;
        S2MidiEntry midi_entries[midi_count];
        S2SoundBankEntry sbank_entries[midi_count];
        // Padded by 0xFFFFFFFF?
        // Followed by B1
    }

    struct S2MidiEntry {
        u32 midi_offset; // From start of S2
        u32 midi_len;
    }

    struct S2SoundBankEntry {
        u8 soundbank_index;
        u8 constant; // 0x7F
        u16 constant; // 0xFFFF
        u32 soundbank_offset; // From start of S2
        u32 tbl_offset; // From start of B1
        u32 tbl_offset; // From start of S2
    }


## B1 Format

This is a soundbank format. This is pretty much the standard ALBank structure used in first party titles. Only Mario Party 1 uses the full B1 format. The sequels use many of the same AL* structures packaged in a different way.

For an example, see `0x1539E40` in Mario Party (U). 

    struct B1 {
        u16 magic; // "B1"
        u16 soundbank_count;
        u32 soundbank_offsets[soundbank_count]; // From start of B1, offsets point to ALBank structs
    }

    struct ALBank {
        u16 count;
        u8 flags;
        u8 pad;
        u32 sample_rate; // 0x7D00 (320000) for example
        u32 percussion_offset; // May be null
        u32 instrument_offsets[count]; // From start of B1, offsets point to ALInst structs
    }

    struct ALInst {
        u8 volume;
        u8 pan;
        u8 priority;
        u8 flags;
        u8 trem_type;
        u8 trem_rate;
        u8 trem_depth;
        u8 trem_delay;
        u8 vib_type;
        u8 vib_rate;
        u8 vib_depth;
        u8 vib_delay;
        u16 bend_range;
        u16 sound_count;
        u32 sound_offsets[sound_count];
    }

    struct ALSound {
        u32 env_offset; // From start of B1, offset to ALEnv
        u32 keymap_offset; // From start of B1, offset to ALKey
        u32 wavetable_offset; // From start of B1, offset to ALWave
        u8 sample_pan;
        u8 sample_volume;
        u8 flags;
    }

    struct ALEnv {
        u32 attack_time;
        u32 decay_time;
        u32 release_time;
        // In MP1, these following two are 16-bit.
        u8 attack_volume;
        u8 decay_volume;
        u16 zero_pad;
    }

    struct ALKey {
        u8 velocity_min;
        u8 velocity_max;
        u8 key_min;
        u8 key_max;
        u8 key_base;
        u8 detune;
    }

    struct ALWave {
        u32 wave_base;
        u32 wave_len;
        u8 type;
        u8 flags;
        u16 zeroes;
        u32 loop_offset; // From start of B1, offset to either ALADPCMLoop or ALRawLoop
        u32 predictor_offset; // Only if type == AL_ADPCM_WAVE
        
        // Elsewhere...
        u8 wave_data[wave_len]; // This is located at TBL[wave_base]
    }

    struct ALADPCMWaveInfo {
        ALADPCMLoop *loop;
        ALADPCMBook *book;
    }

    struct ALADPCMLoop {
        u32 start;
        u32 end;
        u32 count;
        u16 state[0x10]; // aka next 0x20 bytes
    }

    struct ALADPCMBook {
        u32 order;
        u32 npredictors;
        s16 predictors[order * npredictors * 8];
    }

    struct ALRawWaveInfo {
        ALADPCMLoop *loop;
    }

    struct ALRawLoop {
        u32 start;
        u32 end;
        u32 count;
    }


## T3 Format

A custom sound effects container used in Mario Party 1. This has to be a play on "B1", "S2", etc...

    struct T3Header {
        u16 magic; "T3"
        u16 soundfx_count;
        T3SfxTableEntry[soundfx_count];
        u32 zeroes;
        u32 raw_count;
        u32 unknown;
        u32 tbl_offset; // Relative to T3RawTableEntry[] below
        u32 unknown;
        u32 tbl_length;
        u32 unknown;
        u32 * 4 unknown
        T3RawTableEntry[raw_count];
        TBL
    }

    struct T3SfxTableEntry {
        u4 unknown;
        u12 unknown; // Seems like this could almost be sound index too at times.
        s16 unknown;
        u4 unknown;
        u12 raw_sound_index;
        u16 sample_rate;
    }

    struct T3RawTableEntry {
        u32 env_offset;
        u32 zeroes;
        u32 wave_offset
        u8 sample_pan;
        u8 sample_volume;
        u8 flags;
        u8 _zero;
    }

## MBF0 Format

This custom container format is used in the sequels, instead of an S2/B1 container.

    struct MBF0Header {
        u32 magic; "MBF0"
        u32 midi_count;
        u32 zeroes;
        u32 zeroes;
        u16 mystery;
        u16 mystery;
        u16 mystery; // sample rate?
        u16 mystery;
        u16 mystery;
        // ... etc. total header size 0x40
        MBF0TableEntry[midi_count];
        u32 b1_offset;
        u32 b1_length;
        u32 tbl_offset;
        u32 tbl_length;
        // Followed by midi data
    }

    struct MBF0TableEntry {
        u8 mystery; // boolean?
        u8 mystery;
        u8 soundbank_index;
        u8 zero;
        u32 0x07000000
        u32 midi_offset; // from MBF0Header
        u32 midi_length;
    }

## SBF0 Format

This custom container format is used in the sequels for storing sound effects.

    struct SBF0Header {
        u32 magic; "SBF0"
        u32 soundfx_count;
        u32 zeroes;
        u32 zeroes;
        u16 mystery;
        u16 mystery;
        u16 mystery; // sample rate?
        u16 mystery;
        u16 mystery;
        ... more fields
        0x44: u32 raw_count;
        0x54: u32 tbl_offset;
        0x58: u32 tbl_length;
        ... more fields
        0x70: u32 ?;
        SBF0RawTableEntry[raw_count];
        TBL
        SBF0SfxTableEntryOffsets[soundfx_count]; (0x1EEA64C in MP3)
        SBF0SfxTableEntry entries follow
    }

    struct SBF0RawTableEntry {
        u32 env_offset;
        u32 sample_rate;
        u32 wave_offset
        u8 sample_pan;
        u8 sample_volume;
        u8 flags;
        u8 _zero;
    }

    struct SBF0SfxTableEntry {
        u8 num_infos;
        u8 unknown;
        u16 zeroes?;
        u32 zeroes?;
        SBF0SfxTableEntryInner[num_infos];
    }

    struct SBF0SfxTableEntryInner {
        u16 unknown;
        u16 unknown;
        u32 info_offset;
    }

## FXD0 Format

Unknown file format used in all games, the last thing found in every ROM.

    struct FXD0Header {
        u32 magic; "FXD0"
        u32 count; // Count of "hunks"
    }

    // Starting at offset 0x10, there are hunks of size 0x208.