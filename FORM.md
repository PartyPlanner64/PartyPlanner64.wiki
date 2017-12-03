The **FORM** file format appears to be a package format for model data. PartyPlanner64 only needs to do minimal manipulation of FORM structures.

It is speculated that this format is turned into display list(s) at runtime.

## Structure

FORM is simply the name of the file format because the first magic in each file is FORM, but in reality the contents nested within the FORM have the exact same structure but with a different magic; it is a generic data container format.

    struct FormEntry {
        u32/u64 entry_magic; // "FORM" or another identifier
        u32 entry_len; // Length of the entire entry starting just after this u32.
        u8 contents[entry_len];
    }

The `entry_len` is byte-accurate, but the format will always pad the next `FormEntry` to align on 16 bits.

### Entry Types

`FORM` is always the outer entry that holds multiple entries. These are the known entry types and descriptions (if known).

| Type        | Description    |
| :---------- | :------------- |
| `FORM`      | Always just a wrapper around a series of entries.  |
| `HBINMODE`  | Unknown  |
| `OBJ1`      | Object?  |
| `COL1`      | Colors  |
| `MAT1`      | Material?  |
| `ATR1`      | Attributes?  |
| `VTX1`      | Vertex data  |
| `FAC1`      | Faces?  |
| `MTN1`      |   |
| `SKL1`      | Skeleton?  |
| `BMP1`      | Bitmap data  |
| `PAL1`      | Palette data  |
| `STRG`      | Strings.  |
| `MAP1`      | Map?  |

The order in which the types are listed above is the typical order they appear. There may be more than one of the same type (particularly for bitmap and palette data) and the entries of the same type are usually grouped together. It is not known if the ordering or grouping is mandated by the game engine.

#### Color data

This is just a simple array of RGBA32 colors, leading with the number of colors.

    struct COL1Contents {
        u16 color_count; // Number of colors entries
        u32 colors[color_count]
    }

#### MAT1

    struct MAT1Contents {
        u16 count;
        MAT1Entry entries[count];
    }

    struct MAT1Entry {
        // Length 12 bytes each
    }

#### ATR1

    struct ATR1Contents {
        u16 count;
        ATR1Entry entries[count];
    }

    struct ATR1Entry {
        // Length 13 bytes each
    }

#### Vertex data

This includes what you would expect (x, y, z coordinates) as well as some other mysterious values.

    struct VTX1Contents {
        u16 vertex_count;
        u16 mystery1; // Always 0x0001
        f16 mysteryf1; // A float value
        f16 mysteryf2; // A float value
        VTX1VertexEntry vertices[vertex_count];
    }

    struct VTX1VertexEntry {
      f16 x;
      f16 y;
      f16 z; // xyz order not certain
      u8 mystery1;
      u8 mystery2;
      u8 mystery3; // These take either 0 or certain common values (0x78 in particular)

      // Yes, that's 9 bytes per entry
    }

#### Faces data?

    struct FAC1Contents {
        u16 face_count;
        u16 mystery1; // 0x0003?
        u32 mystery2; // 00000000
        FAC1Entry faces[face_count];
    }

    struct FAC1Entry {
        u8 face_type; // 0x16 = 3, 0x35 = 4
        FAC1VtxEntry vtx_entries[3 or 4, based on face_type]
        s16 mystery1;
        s16 mystery2;
        u8 mystery3; // Always 0x36?
    }

    struct FAC1VtxEntry {
        u16 vertex_index; // ? These strictly increase through the FAC1, number equals to # vertices
        u16 mystery1; // 0xFFFF
        f32 mystery2;
        f32 mystery3;
    }

#### Bitmap data

The bitmap data seems to have the following structure.

    struct BMP1Contents {
        u16 mystery; // Palette entry?
        u16 mystery; // 0x0128
        u8 mystery;
        u16 width; // Byte width
        u16 height; // Byte height
        u16 mystery;
        u16 mystery;
        u16 mystery;
        u16 encoded_size; // Size of the encoded image in bytes
        // bitmap data follows
    }

Typically, there are an equal amount of `BMP1` and `PAL1` entries in a FORM, although there may be some way to share palettes.

#### Palette data

The palette data seems to have the following structure.

    struct PAL1Contents {
        u16 mystery; // Matches the first mystery in BMP1Contents
        u16 color_count; // Number of palette entries
        // Palette colors follow one by one
    }

#### Strings

The strings present within FORM typically appear to be file names. They may relate to the rest of the entries of the FORM. These strings are not encoded in the same way as the displayed game text; they appear to be plain ASCII or another standard encoding.

    struct STRGContents {
        u16 str_count; // Number of strings packed within.
        u8[str_count] str_lens; // Byte lengths of each string
        // All the strings one after another follow, no delimiters or null bytes.
    }
