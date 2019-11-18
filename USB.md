## Library
We used Silicon lab's usb-library defined in [em_usb.h](https://siliconlabs.github.io/Gecko_SDK_Doc/ezr32hg/html/em__usb_8h.html)

## Implementation
Psudo code for USB:
1. Wait for connection
2. While connected: wait for data, otherwise: return to step 1

## USB data
The USB-data received from consists of 4bytes, 1 USB-header byte and 3 MIDI-packet bytes. We simply discards the USB-header and sends the MIDI-packet to the MIDI handler.
