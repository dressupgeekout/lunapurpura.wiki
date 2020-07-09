# Introduction

A CLU file represents a color lookup table. Elsewhere, these things are
usually called CLUTs, but PRX (or PRD/PRS) archives can only store file
names with 3-letter extensions, hence, CLU.

XPK raster graphics do not store color information. Instead, each color is
represented by an index. CLUs provide the mapping from the index to its
corresponding RGB values.

Additionally, XPKs do not store a pointer to which CLU ought to be used for
decoding it. However, in nearly all cases, there is exactly one CLU inside
the PRX archive to which a given XPK belongs -- therefore, it's strongly
implied that is the correct CLU.



# File Format

Every CLU begins with the same 8 bytes of magic:

    /* Hexadecimal */
    00 00 00 00 80 00 00 FF

The color information immediately follows. Every CLU specifies exactly 256
colors of 24 bits each (1 byte per RGB subpixel component). The colors
appear in "index order," starting with zero. Thus, when a XPK refers to
color index _n_, that translates to the _n_+1th color in the CLU. (This
implies the only valid color indices are within the range 0 &le; _n_ &le;
255.)

Each color-specifier has the following format:

* A 2-byte marker `80 00`,
* `uint8_t` R value, and then another `uint8_t` of the R value,
* `uint8_t` G value, and then another `uint8_t` of the G value,
* `uint8_t` B value, and then another `uint8_t` of the B value.

Some examples:

    /* RGB decimal (208, 193, 188), a light brown */
    80 00 D0 D0 C1 C1 BC BC

    /* RGB decimal (74, 616, 132), a minty green */
    80 00 4A 4A 10 10 84 84

I don't believe anyone understands why all the colors are effectively stored
twice. I certainly don't get it. Nevertheless, that describes the CLU file
format in its entirety. Therefore, every CLU has a length of exactly 2056
bytes (8-byte header plus 256 colors, 8 bytes per color).
