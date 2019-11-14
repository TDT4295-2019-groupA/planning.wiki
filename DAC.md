Information about the DAC incoming. We'll be using the PCM5102. Most of this is based on reading its data sheet.

For a quick summary of how to send PCM via I2S:
![I2S Format Description](https://i.imgur.com/70JeIKr.png)

f<sub>s</sub> = sampling frequency, t<sub>s</sub> = sample time = 1/f<sub>s</sub>

There are four input ports to the DAC sheet designated for PCM audio source. Some of these ought to be wired to the FPGA, but I'm still figuring them out. They are as follows:
- SCK (System clock): This one needs to be clocked according to our sampling rate, unless we use PLL. I want to use it though. We're using 44.1kHz:
![SCK table](https://i.imgur.com/AJlMek6.png)
- LRCK (Left right word clock): low = L-channel, high = R-channel. This one needs to be clocked at our sample rate. See table.
- BCK (Bit clock): Clocked for every bit we send in. Set it to 32f<sub>s</sub> if we only want to support 16-bit, and 64f<sub>s</sub> if we want to support either 16-bit or 32-bit.
- DIN (Audio data): Standard PCM, MSB first.

All the options we have:
- FMT (Format select): Low for I2S, high for Left-justified; more detail on these are in the DAC data sheet, but I've wired it to ground because I2S seemed like a reasonable choice.
- FLT (Filter select): Low or high gives normal and low-latency interpolation filters respectively. I've currently wired it to ground, but we might want to change that.
- XSMT (Soft mute): This one seems to slowly lower the audio emitted (I think?). If we don't need it we can just wire it to AVDD. <-- THIS IS MY NEMESIS AND I AM SO SORRY.
- DEMP (De-emphasis): [From my reading](https://electronics.stackexchange.com/questions/249441/why-does-an-audio-dac-possess-deemphasis-hardware), this is only used with 44.1kHz, and is meant exclusively for playback of certain CDs where a de-emphasis flag is set to allow for correct playback. Doesn't seem like we need it. Wired to ground.

If it receives a string of 0 data for 1024 LRCK cycles, it mutes itself. This kinda sucks tbh.

## Quick summary of values we expect
Given 32 bit depth and 44.1kHz sampling freq, these are the values we expect on each clock:
- LRCK: 44.1kHz
- BCK: 2.822400MHz
- SCK: Either grounded at 0 -OR- either 5.6448MHz, 8.4672MHz, or 11.2896MHz. We can theoretically go higher, see chart above.