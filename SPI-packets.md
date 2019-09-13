Alt dette er definert i  [reference_implementation.c](https://github.com/TDT4295-2019-groupA/planning/blob/master/reference_implementation.c)

The following is simply *human readable*

# microcontroller_send_global_state_update

| offset | length (bytes) | name             | type   | description                                                                                     |
|:------ |:-------------- |:---------------- |:------ |:----------------------------------------------------------------------------------------------- |
| 0x0000 | 1              | packet_type      | int8U  | = 1 (the magic identifier for this packet type)                                                                                            |
| 0x0001 | 1              | master_volume    | int8U  | The volume knob on PCB                                                                          |
| 0x0005 | 4              | envelope.attack  | int32U | The attack knob on PCB,  [(see here)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound) |
| 0x0009 | 4              | envelope.decay   | int32U | The decay knob on PCB,   [(see here)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound) |
| 0x000b | 2              | envelope.sustain | in16S  | The sustain knob on PCB, [(see here)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound) |
| 0x000c | 4              | envelope.release | int32U | The release knob on PCB, [(see here)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound) |
| 0x0010 | 4 * 16         | pitchwheels[16]  | float32 x 16 * | The pitchwheel position per MIDI channel                                                                                                |

\* subject to change

# microcontroller_send_generator_update(generator_index)



| offset | length (bytes) | name          | type       | description                                     |
|:------ |:-------------- |:------------- |:---------- |:----------------------------------------------- |
| 0x0000 | 1              | packet_type   | int8U      | = 2 (the magic identifier for this packet type) |
|        |                | enabled       | bool       |                                                 |
|        |                | instrument    | int8u |                                                 |
|        |                | note_index    | NoteIndex  |                                                 |
|        |                | channel_index | uint       |                                                 |
|        |                | velocity      | Velocity   |                                                 |

