# SPI
 - TODO: Write about SPI-implementation

# SPI packet description

This is the packets sent from the MCU to the FPGA.
Everything is defined in [fpga.c](https://github.com/TDT4295-2019-groupA/microcontroller/blob/master/src/fpga.c)

The following is simply a bit more *human readable*.

It *might* be somewhat out of date as well if development moves fast.



## microcontroller_send_global_state_update()

| offset | length (bytes) | name             | type       | description                                                                                                                                |
|:------ |:-------------- |:---------------- |:---------- |:------------------------------------------------------------------------------------------------------------------------------------------ |
| 0x0000 | 1              | packet_type      | uint8      | = 1 (the magic identifier for this packet type)                                                                                            |
| 0x0001 | 2              | master_volume    | uint16     | The volume knob on PCB ranges from 0 to 0x3fff                                                                                             |
| 0x0003 | 2              | envelope.attack  | uint16     | The attack knob on PCB,  [(see here for envelope description)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound#sound-envelopes) |
| 0x0005 | 2              | envelope.decay   | uint16     | The decay knob on PCB,   [(see here for envelope description)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound#sound-envelopes) |
| 0x0007 | 1              | envelope.sustain | uint8      | The sustain knob on PCB, [(see here for envelope description)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound#sound-envelopes) |
| 0x0008 | 2              | envelope.release | uint16     | The release knob on PCB, [(see here for envelope description)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound#sound-envelopes) |
| 0x000a | 1 x 16         | pitchwheels[16]  | sint8 x 16 | The pitchwheel position per MIDI channel                                                                                                   |




## microcontroller_send_generator_update(int8U generator_index)

| offset | length (bytes) | name                | type   | description                                                                                                                                                                         |
|:------:|:--------------:|:------------------- |:------ |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0x0000 |       1        | packet_type         | uint8  | = 2 (the magic identifier for this packet type)                                                                                                                                      |
| 0x0001 |       2        | generator_index     | uint16 | which generator this is an update for                                                                                                                                     |
| 0x0003 |       1        | reset_note_lifetime | bool   | if true, note_life on the FPGA is reset to 0                                                                                                                                                 |
| 0x0004 |       1        | enabled             | bool   | Whether the generator should be making sound or not                                                                                                                                 |
| 0x0005 |       1        | instrument          | uint8  | which waveform the generator should use. Values are defined by the *enum* [Instruments](https://github.com/TDT4295-2019-groupA/planning/blob/master/reference_implementation.c#L46) |
| 0x0006 |       1        | note_index          | uint8  | which MIDI note the generator should play            (ranges from 0 to 127)                                                                                                         |
| 0x0007 |       1        | channel_index       | uint8  | which MIDI channel the note is on, used to determine which pitchwheel to listen to    (ranges from 0 to 15)                                                                         |
| 0x0008 |       1        | velocity            | uint8  | how loud this sound should be (ranges from 0 to 127)                                                                                                                                |

