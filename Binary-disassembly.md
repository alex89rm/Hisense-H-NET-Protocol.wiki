This is basically a draft document where I'm documenting the findings of the reverse engineering of the binary of the motherboard. The firmware revision should be C-1919.

UART0 and UART3 are used for the H-LINK communication. UART0 is used for communication with the master controller, while UART3 is used for the indoor/outdoor/remote controller interface.

### H-LINK FRAME
The first byte contains both the source and destination address. When the heatpump need to acknowledge a message, invert the nibble position and add a 0x06.



