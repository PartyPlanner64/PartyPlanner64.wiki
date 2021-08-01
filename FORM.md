The **FORM** file format packages model data. PartyPlanner64 only needs to do minimal manipulation of FORM structures, but does include a model viewer that utilizes much of the data.

This format is interpreted by the game engine at runtime and converted into a format for the N64 to display.

## Structure

The file format is [Interchange File Format](https://en.wikipedia.org/wiki/Interchange_File_Format), with custom chunks. FORM is the given name of the file format on this wiki because the FORM chunk type is the only one used (and it was written prior to discovering IFF).

    struct FormEntry {
        u32 entry_magic; // "FORM" or another identifier
        u32 entry_len; // Length of the contents
        u32 form_type; // "HBIN" (only present on the outer FORM chunk)
        u8 contents[entry_len];
    }

The `entry_len` is byte-accurate, but the format will always pad the next `FormEntry` to align on 16 bits.

### Entry Types

`FORM` is always the outer entry that holds multiple entries. These are the known entry types and descriptions, if known.

| Type        | Description    |
| :---------- | :------------- |
| `FORM`      | Always just a wrapper around a series of entries. |
| `MODE`      | Unknown |
| `EFG`       | Unknown.  For MP2, player models share same EFG value index 210, others are unconfirmed)|
| `OBJ1`      | Objects |
| `COL1`      | Colors |
| `MAT1`      | Materials |
| `ATR1`      | Attributes |
| `VTX1`      | Vertices  |
| `FAC1`      | Faces |
| `MTN1`      | Embedded animation? |
| `BMP1`      | Bitmap data  |
| `PAL1`      | Palette |
| `SKL1`      | Skeleton?  |
| `STRG`      | Strings |
| `MAP1`      | Map? |

The order in which the types are listed above is the typical order they appear. There may be more than one of the same type (particularly for bitmap and palette data) and the entries of the same type are usually grouped together. It is not known if the ordering or grouping is mandated by the game engine.

Throughout many sections, entries will claim a `global_index` that is a global (mostly) unique identifier. This is usually how entries refer to each other, which can be confusing since it usually doesn't match the per-section ordering.

#### Objects

There are different types of objects in a list. Some of the objects refer to others, forming a tree relationship. There may be multiple objects that claim to have the same `global_index`.

    struct OBJ1Contents {
        u16 obj_count;
        u16 mystery1; // 0x0001?
        OBJ1Entry objects[obj_count];
    }

    struct OBJ1Entry {
        u16 entry_len; // Total size of struct
        u8 object_type; // Type of object?
        u16 global_index; // between 0 and obj_count typically

        // What follows depends on object_type
    }

    // Skeleton object.
    struct OBJ1Type10 {
        u16 skeleton_global_index;
        OBJ1ObjTransform transform;
    }

    // A mesh/leaf object
    struct OBJ1Type3A {
        u16 mystery1; // 0x36
        u16 face_index; // index into FAC1
        u16 face_count; // count of faces included, starting at face_index
        OBJ1ObjTransform transform;
        ...
        u16 mystery2; // 0x0001
        u16 mystery3; // Setting bits 0x000X causes some sort of glossy effect. 0x00X0 freezes the object
        u16 mystery4; // Usually 0x37, 0x17, but a value of 0 disables anti-aliasing on textures
    }

    // A grouper object
    struct OBJ1Type3D {
        u16 subobj_count;
        u16 subobj_indices[subobj_count];
        OBJ1ObjTransform transform;
    }

    // These nodes are labeled "null" so likely have limited purpose.
    struct OBJ1Type3E {
    }

    // This is a camera node. There are usually 3 - eye, interest, and upper.
    struct OBJ1Type61 {
        OBJ1ObjTransform transform;
    }

    // Many object types include this common set of positioning data.
    struct OBJ1ObjTransform {
        f32 position_x;
        f32 position_y;
        f32 position_z;
        f32 rotation_x; // degrees
        f32 rotation_y;
        f32 rotation_z;
        f32 scale_x;
        f32 scale_y;
        f32 scale_z;
    }

#### Colors

This is just a simple array of RGBA32 colors, leading with the number of colors.

    struct COL1Contents {
        u16 color_count; // Number of colors entries
        u32 colors[color_count]
    }

#### Materials

    struct MAT1Contents {
        u16 count;
        MAT1Entry entries[count];
    }

    struct MAT1Entry {
        u16 mystery1; // Affects lighting
        u16 color_index; // Color of the material
        u16 mystery2;
        f32 mystery3;
        u16 mystery4;
    }

#### Attributes

Each face can specify an index to an attribute. Attributes define the behavior of a bitmap texture.

    struct ATR1Contents {
        u16 count;
        ATR1Entry entries[count];
    }

    struct ATR1Entry {
        u16 size;
        u8 mystery1; // Changing from 2A makes model darker?
        s16 mystery2;
        WrappingMode x_behavior;
        WrappingMode y_behavior;
        u8 mystery3;
        u8 mystery4;
        u8 mystery5;
        u16 bmp_global_index; // Associated bitmap
        u8 mystery6;
    }

    enum WrappingMode {
        MirroredRepeatWrapping = 0x2C;
        RepeatWrapping = 0x2D;
        Clamp = 0x2E;
    }

#### Vertices

Represents vertices in the model. When vertices need to be shared by different faces, there is simply a duplicate vertex.

    struct VTX1Contents {
        u16 vertex_count;
        u16 mystery1; // Always 0x0001
        f32 scale; // Multiple against all xyz values
        VTX1VertexEntry vertices[vertex_count];
    }

    struct VTX1VertexEntry {
      f16 x;
      f16 y;
      f16 z;
      s8 normal_x; // Should be converted with x/(127+(x<0))
      s8 normal_y;
      s8 normal_z;
    }

#### Faces

    struct FAC1Contents {
        u16 face_count;
        u16 mystery1; // 0x0003?
        u32 mystery2; // 00000000
        FAC1Entry faces[face_count];
    }

    struct FAC1Entry {
        u8 face_type; // 0x16 = 3, 0x35 = 4
        FAC1VtxEntry vtx_entries[3 or 4, based on face_type]
        s16 material_index; // Index into MAT1
        s16 atr_index; // Index into ATR1. Can be -1 (0xFFFF).
        u8 mystery3; // Has certain values, 0x36 is one
    }

    // Speculation on mystery3 above:
    // 0x36: Face colors
    // 0x37: Vertex colors
    // 0x38: ?? (related to MAP1)?

    struct FAC1VtxEntry {
        u16 vertex_index; // ? These strictly increase through the FAC1, number equals to # vertices
        s16 material_index; // When not 0xFFFF, index into MAT1
        f32 u; // Texture coord, between 0 - 1.0, sometimes negative
        f32 v; // Texture coord
    }

#### MTN1

    struct MTN1Contents {
        u16 mystery1; // index?
        u8 count;
        u16 mystery2; // 0x0082
    }

    struct MTN1Entry {
        u16 mystery1; // 0x0034, 0x0026
        u8 mystery2; // 0x0D
        u8 mystery3; // 0x4C, 0x17
        u16 zeroes?;
        MTN1SubEntry subentries[count];
    }

    struct MTN1SubEntry {
        u16 mystery1; // 0x0082
        u8 mystery2; // 0x45, 0x46, 0x47
        u16 mystery3; // 0x2354
        u8 count;
        MTN1SubSubEntry subsubentries[count];
    }

    struct MTN1SubSubEntry {
        u16 mystery1; // 0x00, 0x42, 0x81
        f32 mystery2;
        ?32 mystery3;
        ?32 mystery4;
    }


#### Bitmap data

Represents a bitmap image, used for texturing the model.

    struct BMP1Contents {
        u16 global_index;
        u16 format;
        u8 color_count; // Or `u8 bpp` for non-paletted
        u16 width; // Byte width
        u16 height; // Byte height
        u16 palette_global_index; // Associated palette
        u16 mystery1; // Only present for format == 0x128
        u32 encoded_size; // Size of the encoded image in bytes
        // bitmap data follows
    }

The bitmap data varies based on the `format` specified in the BMP1 header.

| Type        | Description    |
| :---------- | :------------- |
| `0x128`     | Paletted data |
| `0x228`     | Paletted data, but there's extra RGBA data too? |
| `0x127`     | Raw 32-bit RGBA `RRGGBBAA` or 16-bit `5551` |
| `0x126`     | Appears to be 24-bit per pixel |
| `0x125`     | Grayscale? Often used with shadows/effects |
| `0x124`     | 4 bits per color? |

#### Palette

Defines colors for a bitmap.

    struct PAL1Contents {
        u16 global_index;
        u16 color_count; // Number of palette entries
        RGBA colors[color_count]
    }

#### Skeleton

SKL1 represents the model skeleton. Like OBJ1, there is also a tree hierarchy, and the OBJ1ObjTransform sub-structure is even shared. But the tree is represented differently; the first SKL1 entry is the root and each entry is marked as being a parent / having a sibling.

    struct SKL1Contents {
        u16 global_index;
        u8 entry_count;
    }

    struct SKL1Entry {
        u8 mystery1; // 0x01
        u16 obj_global_index; // Refers to an OBJ1 entry, usually 0x3A type
        OBJ1ObjTransform transform;
        // some zeroes
        u16 next_sibling_relative_index;
        u16 is_parent_node; // bool
        u8 mystery2; // 0x1C
    }

#### Strings

The strings present within FORM appear to be file names. They appear to correlate to other entries by `global_index`. These strings are not encoded in the same way as the displayed game text; they appear to be plain ASCII or another standard encoding.

    struct STRGContents {
        u16 str_count; // Number of strings packed within.
        u8 str_lens[str_count]; // Byte lengths of each string
        // All the strings one after another follow, no delimiters or null bytes.
    }
