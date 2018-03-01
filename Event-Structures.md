The Engine Overview gives a summary of the event system. This page is intended to detail the specifics of the **event structures** that make up the event system.

## Space Event Table

The **space event table** begins abruptly, and simply acts as a mapping structure from space index to event list. It is an array of the following structure:

    struct EventTableEntry {
      u16 space_index;
      u16 padding;
      void *event_list;
    }

The end of the table is signified by `space_index == 0xFFFF (-1)`.

For the rare events that occur per-turn, numbers lower than `-1` are used for the `space_index`.

## Event List

An **event list** specifies a sequence of events that should occur.

While the space event table is one contiguous structure, the event lists it points to are all not necessarily contiguous; in practice, they are though, and tend to be found right above the table. There is sometimes other small bits of data intermittent between the lists though, like argument data that is associated with one of the events.

An event list is an array of the following structure:

    struct EventListEntry {
      u16 activation_type;
      u16 execution_type;
      void *event_fn;
    }

The end of the list is signified by an `EventListEntry` composed of all `0x00`s.

### Activation Types

The **activation type** determines under what situations the event code will execute.

| Type  | Description |
| :-----| :---------- |
| `0x1` | Walk over the space. |
| `0x3` | Land on the space. |
| `0x7` | Per-turn event. |
| `0x8` | Walk over or start on the space. |

### Execution Types

The **execution type** determines how the event function is executed

| Type  | Description |
| :-----| :---------- |
| `0x1` | The game `JALR`s the function directly. |
| `0x2` | The game's process system is used to execute the function. |

## Event Function

The event function is simply a MIPS function that executes the event logic.

`A0` seems to be set to the current space index, though in practice you could obtain that from other places in RAM.

> TODO: Is A0 the same for process-executed functions?
