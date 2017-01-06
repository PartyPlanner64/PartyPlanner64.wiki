PartyPlanner64 only does the minimum to keep audio functional when shifting ROM sections around.

The audio section begins abruptly after the last HVQ file in the HVQ filesystem. There are around half a dozen sections that the game points into, though their exact purpose is unknown.

See the [audio tracks](/PartyPlanner64/PartyPlanner64/wiki/Audio-Tracks) page for the listing of songs in the game.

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
        u32 mystery_offset1;
        u32 mystery_offset2;
    }


## B1 Format

This is a soundbank format. For an example, see `0x1539E40` in Mario Party (U).

    struct B1 {
        u16 magic; // "B1"
        u16 soundbank_count;
        u32 soundbank_offsets[soundbank_count]; // From start of B1
    }

    // Following the offsets, it appears they point towards the end of the pointed-to soundbanks.