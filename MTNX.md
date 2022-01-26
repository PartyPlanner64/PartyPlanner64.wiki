The **MTNX** file format contains keyframe animation ("motion") data.

This file format is found exclusively in the main filesystem, both compressed and decompressed.

| Offset   | Description |
| :------- | :---------- |
| `0x0`    | `"MTNX"` magic |
| `0x4`    | `u32 byte_length` (excluding the magic above) |
| `0x8`    | `u16 track_count` |
| `0xA`    | `u16 total_keyframes` |
| `0xC`    | `u32 unknown_track_flags_offset` |
| `0x10`   | `u32 keyframes_offset` |
| `0x14`   | `u32 data_offset` |
| `0x18`   | `u32 track_offsets[track_count]` (points to `MTNXTrack` below)|

The remainder of the file is composed of four arrays of data.

    struct MNTXBody {
        u8 unknown_track_flags[track_count];
        u16 keyframes[];
        MTNXKeyframeData data[];
        MTNXTrack tracks[track_count];
    }

#### Tracks

A track associates data with keyframes.

    struct MTNXTrack {
        MTNXTrackType (u8) type;
        MTNXDimension (u8) dimension;
        u8 mystery1;
        u24 zeroes;
        u16 total_frames;
        u8 mystery; // 0x80
        // The obj being animated by this track.
        // An index to a type 0x3D object in OBJ1 - not global index!
        u8 obj_index;
        u16 keyframes_index;
        u16 data_index;
        u16 keyframe_count;
    }

    enum MTNXTrackType {
        Transform = 0x17
        Rotation = 0x4C
        Scale = 0x1B
    }

    enum MTNXDimension {
        X = 0x45
        Y = 0x46
        Z = 0x47
    }

#### Unknown Track Flags

There is a `u8` array of unknown flags. For the below example, all values are 0x0D. Setting any of the values to 0x00 will cause the corresponding animation track to be ignored. More information is needed about these flags.

    Struct MTNX Unknown Track Flags {
    // Mario's Punch (MP2)
        u8 X position flag       // = 0x0D (model top joint)
        u8 Y position flag       // =  0x0D (model top joint)
        u8 Z position flag       // =  0x0D (model top joint)        
        u8 X rotation flag       // =  0x0D (model top joint)
        u8 Y rotation flag       // =  0x0D (model top joint)
        u8 Z rotation flag       // =  0x0D (model top joint)
        u8 X rotation flag       // =  0x0D (model head)
        u8 Y rotation flag       // =  0x0D (model head)
        u8 Z rotation flag       // =  0x0D (model head)   
        // ... etc
    }

There is an asm jump table located at 0x80039D8C which checks for these values in this order;

        enum MTNX_Unknown_Track_Flags {
            0x0D    // default
            0x4E    // mystery
            0x4C    // mystery
            0x4D    // mystery
            0x17    // mystery
            0x4F    // mystery
            0xXX    // if here, ignore track
        }


#### Keyframes

The keyframes data contains the keyframe numbers that `MTNXTrack` entries point to. This is simply a buffer of `u16`s, which typically are grouped into bunches of incrementing numbers.

#### Data

A single keyframe is associated with 12 bytes (3 floats). The data section of the MTNX is simply all the keyframe data bunched together.

    struct MTNXKeyframeData {
        // For a translation transformation, this would be a target value (`x` coord value for example)
        f32 value1;

        // Not sure what these are, they do have interesting effects though.
        f32 value2;
        f32 value3;
    }
