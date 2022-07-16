# Introduction

XPK is a raster graphics format. The format is not only used in Purple Moon
games; Presage Software seemed to use it in other games from the same era.
In fact,
[Anthony Kozar and Toastline have previously described the XPK
format](http://www.anthonykozar.net/loderunner/formats/42_XPK_Graphics_Format.html)
as it's used in
[_Lode Runner 2_](https://www.mobygames.com/game/lode-runner-2).
However, there's a key difference between how XPK is used in _Lode Runner 2_
versus Purple Moon's games ("C02" versus "B01") so I'll try to describe the
entire format in this document, without requiring the reader to consult
Toastline's research.


# General Principles

A single XPK file may specify one or more individual graphics. For example,
it may specify a single still image, or perhaps the individual frames of an
animation. It's not currently well understood how the multiple-image format
works, so this document currently describes the structure of a single image.
With that in mind:

- A single XPK graphic describes a raster of pixels.
- Each pixel is either fully opaque with a color, or fully transparent.
  ("Boolean" transparency, no alpha blending to worry about.)
- When decoding the image, one starts with a fully transparent canvas, and
  then fills in some, all, or none of the canvas with "paint" according to
  the instructions listed in the XPK file. I.e., there's no such thing as
  "transparent paint."
- The dimensions of the canvas, and other such metadata, is accessible in a
  header which precedes the drawing instructions.
- Color information is never stored directly in a XPK. Instead, colors are
  identified only by an index in a color lookup table (CLU). Therefore, one
  must "attach" a CLU to a XPK in order to properly decode the XPK.


## Instructions

Luna Purpura has not consulted source code nor documentation of any kind
from Presage Software. Therefore, the names of instructions are entirely
Luna Purpura's invention.

In the following table, _(NEWLINE)_ means: "Go to the beginning of the next
line", that is: **_x_ := 0** and **_y_ := _y_+1**

| Prefix | Name | Description |
| ---    | ---  | ---         |
| 0x0<i>n</i> (_n_ != 1)  | `XPKINST_REPEAT`         | (see "The Repeat-Stack") |
| 0x01                    | `XPKINST_REPEAT_END`     | (see "The Repeat-Stack") |
| 0x1<i>n</i>             | `XPKINST_BIGREPEAT`      | (see "The Repeat-Stack") |
| 0x2<i>n</i>             | `XPKINST_XSKIP`          | Skip _n_ bytes in the _x_ direction |
| 0x3<i>n</i>             | `XPKINST_BIGXSKIP`       | Skip _n_+16 bytes in the _x_ direction |
| 0x4<i>n</i>             | `XPKINST_RLE`            | The following color will be painted _n_ times |
| 0x5<i>n</i>             | `XPKINST_BIGRLE`         | The following color will be painted _n_+16 times |
| 0x6<i>n</i>             | `XPKINST_DIRECT`         | The following _n_ bytes represent individual colors |
| 0x7<i>n</i>             | `XPKINST_BIGDIRECT`      | The following _n_+16 bytes represent individual colors |
| 0x8<i>n</i> (_n_ != 1)  | `XPKINST_LINEREPEAT`     | (see "The Repeat-Stack") |
| 0x81                    | `XPKINST_LINEREPEAT_END` | (see "The Repeat-Stack") |
| 0x9<i>n</i>             | `XPKINST_BIGLINEREPEAT`  | (see "The Repeat-Stack") |
| 0xA0                    | `XPKINST_SETXNL`         | _(NEWLINE)_, but the next 2-byte word is the new _x_ coordinate |
| 0xA<i>n</i> (_n_ != 0)  | `XPKINST_SETXNL`         | _(NEWLINE)_, but _n_ is the new _x_ coordinate |
| 0xB<i>n</i>             | `XPKINST_BIGSETXNL`      | _(NEWLINE)_, but _n_+16 is the new _x_ coordinate |
| 0xC<i>n</i>             | `XPKINST_RLENL`          | _(NEWLINE)_, and the following color will be painted _n_ times |
| 0xD<i>n</i>             | `XPKINST_BIGRLENL`       | _(NEWLINE)_, and the following color will be painted _n_+16 times |
| 0xE<i>n</i>             | `XPKINST_DIRECTNL`       | _(NEWLINE)_, and the following _n_ bytes represent individual colors |
| 0xF<i>n</i>             | `XPKINST_BIGDIRECTNL`    | _(NEWLINE)_, and the following _n_+16 bytes represent individual colors |


### The Repeat-Stack

Some instructions are to be interpreted as if there is a simple sort of stack machine.

The instructions `XPKINST_REPEAT` and `XPKINST_BIGREPEAT` indicate the
beginning of a range of instructions, and `XPKINST_REPEAT_END` marks the end of
that range.

Similarly, the instructions `XPKINST_LINEREPEAT` and `XPKINST_BIGLINEREPEAT`
indicate the beginning of a different sort of range of instructions -- and
`XPKINST_LINEREPEAT_END` marks the end.

- `XPKINST_REPEAT` (0x0<i>n</i>, _n_ != 1) means: the instructions within the
  range will be repeated _n_ times.

- `XPKINST_BIGREPEAT` (0x1<i>n</i>) means: the instructions within the
  range will be repeated _n_+16 times.

- `XPKINST_LINEREPEAT` (0x8<i>n</i>, _n_ != 1) means: the instructions within
  the range will be repeated _n_ times, but with a _(NEWLINE)_ after each
  iteration.

- `XPKINST_BIGLINEREPEAT` (0x9<i>n</i>) means: the instructions within the
  range will be repeated _n_+16 times, but with a _(NEWLINE)_ after each
  iteration.
