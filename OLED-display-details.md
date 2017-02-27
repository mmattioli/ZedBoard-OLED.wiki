# Display orientation

As noted [here][Pmod OLED - Digilent blog], there are three specific SPI commands that need to be sent which reflect the orientation of the display; the table below reflects what these values are relative to the orientation of the ZedBoard.

|Command|Normal|Inverted|
|---|---|---|
|Segment Re-map|`0xA0`|`0xA1`|
|COM Output Scan Direction|`0xC0`|`0xC8`|
|COM Pins Hardware Configuration|`0x00`|`0x20`|

# Displaying text

The OLED display has a width of 128 pixels and a height of 32 pixels (128x32); each character displayed has a width of 8 pixels and a height of 8 pixels (8x8) which results in **4 usable rows each of which can hold 16 characters**.

A 2D array of size 4x16 holds 64 characters which are represented by 8-bit (1-byte) hexadecimal values. The hexadecimal representation of `Hello world!` is:

```
0x48 0x65 0x6c 0x6c 0x6f 0x20 0x77 0x6f 0x72 0x6c 0x64 0x21 0x20 0x20 0x20 0x20
H    e    l    l    o         w    o    r    l    d    !
```

[Pmod OLED - Digilent blog]: https://blog.digilentinc.com/product-profile-pmod-oled-and-pmod-oledrgb/