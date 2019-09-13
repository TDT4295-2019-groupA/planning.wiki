# SPI packet description

Dette er pakkene sendt fra mikrokontrolleren til FPGA.
Alt er definert i [reference_implementation.c](https://github.com/TDT4295-2019-groupA/planning/blob/master/reference_implementation.c)

The following is simply a bit more *human readable*.

*might* be somewhat out of date if development moves fast.



## microcontroller_send_global_state_update()

| offset | length (bytes) | name             | type           | description                                                                                                                                |
|:------ |:-------------- |:---------------- |:-------------- |:------------------------------------------------------------------------------------------------------------------------------------------ |
| 0x0000 | 1              | packet_type      | int8U          | = 1 (the magic identifier for this packet type)                                                                                            |
| 0x0001 | 1              | master_volume    | int8U          | The volume knob on PCB                                                                                                                     |
| 0x0005 | 4              | envelope.attack  | int32U         | The attack knob on PCB,  [(see here for envelope description)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound#sound-envelopes) |
| 0x0009 | 4              | envelope.decay   | int32U         | The decay knob on PCB,   [(see here for envelope description)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound#sound-envelopes) |
| 0x000b | 2              | envelope.sustain | in16S          | The sustain knob on PCB, [(see here for envelope description)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound#sound-envelopes) |
| 0x000c | 4              | envelope.release | int32U         | The release knob on PCB, [(see here for envelope description)](https://github.com/TDT4295-2019-groupA/planning/wiki/Sound#sound-envelopes) |
| 0x0010 | 4 x 16         | pitchwheels[16]  | float32 x 16 * | The pitchwheel position per MIDI channel                                                                                                   |

\* subject to change




## microcontroller_send_generator_update(int8U generator_index)


| offset | length (bytes) | name                | type   | description                                                                                                                                                                         |
|:------:|:--------------:|:------------------- |:------ |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0x0000 |       1        | packet_type         | int8U  | = 2 (the magic identifier for this packet type)                                                                                                                                     |
| 0x0001 |       1        | reset_note_lifetime | bool   | if true, note_life on the FPGA is reset to 0                                                                                                                                        |
| 0x0002 |       2        | generator_index     | int16U | which generator this is an update for                                                                                                                                               |
| 0x0004 |       1        | enabled             | bool   | Whether the generator should be making sound or not                                                                                                                                 |
| 0x0005 |       4        | instrument          | int32U | which waveform the generator should use. Values are defined by the *enum* [Instruments](https://github.com/TDT4295-2019-groupA/planning/blob/master/reference_implementation.c#L37) |
| 0x0009 |       1        | note_index          | int8U  | which MIDI note the generator should play            (ranges from 0 to 127)                                                                                                         |
| 0x000a |       1        | channel_index       | int8U  | which MIDI channel the note is on, used to determine which pitchwheel to listen to    (ranges from 0 to 15)                                                                         |
| 0x000b |       1        | velocity            | int8U  | how loud this sound should be (ranges from 0 to 128)                                                                                                                                |

