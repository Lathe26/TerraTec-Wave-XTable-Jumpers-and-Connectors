# TerraTec Wave XTable Jumpers and Connector Pinouts

The TerraTec Wave XTable wavetable daughterboard has the standard WaveBlaster 26-pin connector.  Unlike other typical wavetable daughterboards, it also has an undocumented jumper block and two other connectors.  This document covers the jumper block and the two connectors.

![Top-side of Wave XTable](docs/Wave_XTable_1.jpg)

![Bottom-side of Wave XTable](docs/Wave_XTable_2.jpg)

## Jumpers

The one set of jumpers (on jumper block P1) determine which of the 2 ROM chips (U2 and U4) are at the lower memory location versus higher memory location.

Jumper block P1 pysical pinout arrangement:

|   |   |   |
|---|---|---|
| 2 | 4 | 6 |
| 1 | 3 | 5 |

![Jump block P1 with jumpers in the default positions](docs/Wave_XTable_3.jpg)

A jumper can connect pin 4 to either pin 2 or 6.  A 2nd jumper can be connect pin 3 to pin 1 or 5.

However, the board only produces audio when two jumpers are installed that connect pins 1 and 3 and pins 2 and 4, respectively.  This configuration puts ROM chip U2 at the lower memory location and ROM chip U4 at the higher memory location.  All other jumper configurations using one or two jumpers fail to produce audio.


| Pin | Purpose                         | Connects to part and pin |
|-----|---------------------------------|--------------------------|
|  1  | ROM chip U4 is at high address  | UD1's pin 5 (1Y1 output) |
|  2  | ROM chip U2 is at low address   | UD1's pin 4 (1Y0 output) |
|  3  | Connects to pin 1 or 5 only     | U4's pin 26 (CE#)        |
|  4  | Connects to pin 2 or 6 only     | U2's pin 26 (CE#)        |
|  5  | ROM chip U4 is at low address   | UD1's pin 4 (1Y0 output) |
|  6  | ROM chip U2 is at high address  | UD1's pin 5 (1Y1 output) |

## Components

Below is a (partial) list of components:

| Designator | Part                     | Description
|------------|--------------------------|--------------
| U2         | Macronix 29LV640MBTC-90G | 64 Mb NOR FLASH, 90ns, in 48-pin TSOP package
| U3         | Dream SAM9708-LQ         | 128-voice integrated sound synthesizer
| U4         | Macronix 29LV640MBTC-90G | 64 Mb NOR FLASH, 90ns, in 48-pin TSOP package
| U7         | Burr-Brown PCM1739E      | Burr-Brown 24-bit, 192kHz, audio-stereo D/A
| U9         | Hynix HY57V161610FTP-6   | 2MB SRAM (2x banks of 512K x 16)
| UD1        | Philips 74LVC139D        | Dual 2-to-4 decoder

## Connector Pinouts

There are 3 main connectors on the Wave XTable board.  They are the standard WaveBlaster connector JP2 (bottom side of board), right-angle pin connector JP1, and the edge-connctor.

**WaveBlaster connector JP2** is the standard 26-pin pinout that support MIDI input and analog audio left and right outputs.  It does not support MIDI output or analog inputs.

**Right-angle pin connector JP1** is also has 26 pins.  However, it not WaveBlaster compatible.  Odd numbered pins are located on the top row with pin 1 on the *right*.  These pins are either signal pins or not connected.  Even numbered pins are located in the bottom row ith pin 2 on the *right*.  These pins are all GND.  The below table is ordered such that it can be rotated 90 degrees to match JP1's physical pin locations.

| Purpose | Pin | Pin | Purpose
|---------|-----|-----|--------
| GND     | 26  | 25  | PCM_SCLK (U7 pin 5)
| GND     | 24  | 23  | PCM_BCLK (U7 pin 3)
| GND     | 22  | 21  | PCM_LRCK (U7 pin 1)
| GND     | 20  | 19  | PCM_DATA (U7 pin 2)
| GND     | 18  | 17  | n.c.
| GND     | 16  | 15  | n.c.
| GND     | 14  | 13  | n.c.
| GND     | 12  | 11  | n.c.
| GND     | 10  | 19  | MIDI1_OUT (U3 pin 31)
| GND     |  8  |  7  | n.c.
| GND     |  6  |  5  | n.c.
| GND     |  4  |  3  | n.c.
| GND     |  2  |  1  | n.c.

![Right-angle pin connector, the triangle indicates position of pin 1](docs/Wave_XTable_4.jpg)

**Edge-connector** has 50-pins.  There are no labels indicating which pin is pin 1 nor what the numbering pattern in.  For purposes of this documenation, the numbering pattern was arbitrarily chosen to be similar to the right-angle pin connector JP1.  Thus, odd numbered pins are on the top-side of the board with pin 1 on the *right*.  These pins are signals, power, GND, or not connected.  A number of these signals can be disconneced by removing various 0 Ohm resistors.  Even numbered pins are on the bottom-side with pin 2 positions directly underneath pin 1.  These pins are all GND.  The below table is ordered such that it can be rotated 90 degrees to match the edge-connector's physical pin locations. 

| Purpose | Pin | Pin | Purpose
|---------|-----|-----|--------
| GND     | 50  | 49  | PCM_SCLK (U7 pin 5)
| GND     | 48  | 47  | PCM_BCLK (U7 pin 3)
| GND     | 46  | 45  | PCM_LRCK (U7 pin 1)
| GND     | 44  | 43  | PCM_DATA (U7 pin 2)
| GND     | 42  | 41  | n.c.
| GND     | 40  | 39  | n.c.
| GND     | 38  | 37  | n.c.
| GND     | 36  | 35  | n.c.
| GND     | 34  | 33  | MIDI1_OUT (U3 pin 31)
| GND     | 32  | 31  | n.c.
| GND     | 30  | 29  | n.c.
| GND     | 28  | 27  | n.c.
| GND     | 26  | 25  | n.c.
| GND     | 24  | 23  | RESET#
| GND     | 22  | 21  | MIDI1_IN (U3 pin 29)
| GND     | 20  | 19  | +12V 
| GND     | 18  | 17  | +12V
| GND     | 16  | 15  | n.c.
| GND     | 14  | 13  | n.c.
| GND     | 12  | 11  | +5V
| GND     | 10  |  9  | +5V
| GND     |  8  |  7  | GND
| GND     |  6  |  5  | GND
| GND     |  4  |  3  | Audio Out left
| GND     |  2  |  1  | Audio Out right
