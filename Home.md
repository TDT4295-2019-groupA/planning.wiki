Ta en titt på [psuedo.c](https://github.com/TDT4295-2019-groupA/planning/blob/master/psuedo.c) for planlagt synth pipeline.



# Oppgavebeskrivelse

*(kopiert fra PDF)*

## Introduction

This years project will focus on digital audio. There will be two groups, each
group building a type of audio device. Group A will build a digital polyphonic
synthesizer, group B will build a digital sound eect device.

### Group A: Digital Polyphonic Sound Synthesizer

Figure 1: Legendary DX7 Synthesizer
![](https://img-new.cgtrader.com/items/910308/88ce7590a7/synthesizer-yamaha-dx7-3d-model-max-obj-3ds-fbx-ma-mb-mtl.jpg)

The assignment is to create a sound synthesizer capable of producing several
tones of sound at the same time, mixed together into a single (or stereo) output
channel(s).

#### Minimum Requirements

- Minimum two polyphonic channels, mixed into one
- Either include a custom keyboard, or interface an o-the-shelf keyboard
- Include an analog sound output jack

#### Sound Generation

Many ways of generating digital sound are used in digital synthesizers, and the
project group must choose their preferred method. In its simplest form, a sound
synthesizer is an oscillator oscillating at a certain ground frequency
(corresponding to the chosen key on the keyboard). The output from the
oscillator is fed to the Digital-Analog-Converter (DAC), possibly through one or
more sound modules, such as a sound envelope generator and filters. The
complexity can span from a simple square waveform to a complex waveform formed
through several stages of DSP modules, possibly with mixed sampled and generated
components.