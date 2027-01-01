# VCF_8031 EPROM Files and Other Tidbits

[![Check Markdown Links](https://github.com/Andy4495/VCF8031-EPROMs/actions/workflows/check-links.yml/badge.svg)](https://github.com/Andy4495/VCF8031-EPROMs/actions/workflows/check-links.yml)

This repo contains additional EPROM files, a hardware fix, and other information related to the [VCF_8031 project][1] that others might find useful.

The [VCF_8031 project][1] created by [channelmaniac][1a] for VCF Southwest 2024 is an easy-to-build single board computer based on the Intel 8031 microcontroller. The project repo includes an instruction manual, PCB Gerber files, and the BASIC-51 software for the EPROM.

The [VCF_8031 project][1] repo also includes an optional expansion board which contains two EPROMS, an 8Kx8 RAM, and address decoding logic. The intended purpose of the expansion board is to support [CamelForth][4], but the board is designed in such a way that it could be used for other program expansions.

## EPROMs

### Main Processor Board

The [VCF_8031 repo][1] includes the [binary file][9] to program the EPROM with BASIC-52 for the main processor board. This is a binary version of the [Intel Hex file][10] published on <https://www.dos4ever.com/>.

### Expansion PCB Board

The Expansion PCB holds two EPROMS, each needing its own program file. [VCF_8031][1] includes an Intel Hex formatted file for the CamelForth software (ROM1/U2), but only includes the assembly listing of the BASIC Keyword Extension code needed for ROM0/U1. It does not include the binary file needed to program the Keyword Extension EPROM (ROM0/U1).

Since the A51 assembler is "vintage" and can be cumbersome to install on modern PCs, I manually created hex and binary versions of the code needed to implement the Keyword Extensions for ROM0/U1 on the Expansion PCB.

I also created a binary version of the CamelForth hex file, in case your EPROM programmer does not support Intel HEX format.

- CamelForth EPROM (ROM1/U2) binary format [download][51]
  - Note that this file is available from the [VCF_8031][1] repo in [Intel Hex format][50]
- Keyword Extension EPROM (ROM0/U1) binary format [download][53]
  - Intel Hex format [download][52]

## Main Processor Board Notes

### Schematic and PCB Error

IC U5 (74HCT00) is not necessary, and incorrectly generates the `/OE` signal for the RAM. Instead of populating U5, just place a jumper between pins 10 and 11 of the U5 footprint. This change directly connects the `/RD` signal from the 8031 to the `/OE` signal of the RAM.

The 8031 only generates a `/RD` signal when reading from external data (RAM) space. The `A15` address line is connected to the RAM `/CE` input. These signals together fully decode the external RAM from `$0000` to `$7FFF`.

This incorrect address decoding of the RAM chip causes bus contention with the Expansion PCB, resulting in only specific types of EPROM chips to work on the expansion board.

### Alternate Power Connection

As noted by Usagi Electric in his [video][2], it can be usful to bring +5V power to the serial connector CN3. I soldered a wire under the board from U7/OUT pin to CN3 pin 1 (the pin marked with a dot on the silkscreen).

If you have a regulated +5V power supply available, it is not necessary to populate the power section of the PCB. This means that you do not need to install regulator U7 or capacitors C9, C10, C11, C12.

If you power the board through CN3 pin 1 (for example if you are using an FTDI TTL serial to USB adapter), then you also don't need to populate barrel connector CN4.

If you want to power the board using a regulated +5V supply through the barrel connector CN4, then install a jumper wire between the IN and OUT pins on U7.

### Connecting TTL to Serial Adapter

If using a TTL serial to USB adapter - sometimes called "FTDI Adapter" like [this one][12] - be sure to use a +5V version. You can power the board with the FTDI adapter if you modified the board to route the +5V signal to CN3 pin 1. Connect CN3 TX pin to FTDI TX pin and CN3 RX pin to FTDI RX pin.

Note that the FTDI pin ordering is different from CN3, so you can't just plug an FTDI board directly into CN3. Either use jumper wires to connect +5V, GND, TX, RX or create an adapter board to properly route the signals.

### 8031/8051 Variants

There are many variants and clones in the 8031/8051 family. Since the board ties the `/EA` signal (pin 31) to ground, many of these variants will work in addition to the Intel 8031. Pre-programmed chips (e.g. 8051 chips with "P") suffix will not work, as they have the security bit enabled from the factory and do not allow external memory access even if the EA pin is pulled low.

I have successfuly tested Siemens [SAB-C501G][14] (8051 clone) with the board.

### BASIC-52 Easter Egg

Type \<control-w\> \<control-c\> to print the BASIC-52 author names.

## Expansion PCB Board Notes

### EPROM Chip Types

The Expansion PCB [ReadMe][15] mentions that only SGS M2764A or ST M2764A EPROM chips work with the Expansion PCB. This is caused by the incorrect Main Processor Board RAM `/OE` signal decoding. If you implement the Main Processor Board fix [above](#schematic-and-pcb-error), then pretty much any 8Kx8 EPROM should work. I have successfully used Intel 2764A (250ns), National 27C64 (200ns), and ST 27C64 (100ns) parts.

### U4 - 74'00 Quad NAND Gate Alternates

The PCB and Expansion PCB Kit Instructions list a 74LS00 part for U4. Note that 74HC00 or 74HCT00 will also work. Feel free to use whichever you have available in your parts inventory.

### BASIC-52 Keyword Extension

Chapter 12 of the BASIC-52 [Reference Manual][6] describes the process for adding keywords to BASIC-52, including code examples. This is the method used by VCF_8031 to add the "CAMEL" keyword to invoke CamelForth when using the Expansion PCB.

The following explains how VCF_8031 implements CamelForth, and the same procedure can be used to add other keywords. The code below is largely copied from the [Reference Manual][6], with some minor changes to implement the `CAMEL` keyword to invoke CamelForth:

1. Inform BASIC-52 of the expansion option:

    ```asm
        ORG    2002H
        DB     5AH         ; Tell BASIC-52 to call external code memory location 2048H

        ORG    2048H
        SETB   2DH         ; Tell BASIC-52 that the expansion option is available
        RET
    ```

2. When BIT 2DH is set, BASIC-52 will call location 2078H to load the address of the lookup table for new tokens:

    ```asm
        ORG    2078H
        MOV    DPTR,#USER_TABLE
        RET
    ```

3. There are 16 available user tokens IDs, numbered from 10H to 1FH. The user table starts with the token ID, then the ASCI text representing that token ID, followed by 00H to indicate the end of the ASCI token. The end of the token table is indicated with 0FFH.

    ```asm
    USER_TABLE:
        DB     10H         ; FIRST TOKEN
        DB     ‘CAMEL’     ; USER KEYWORD
        DB     00H         ; KEYWORD TERMINATOR

        DB     0FFH        ; END OF USER TABLE
    ```

4. BASIC-52 calls location 2070H to load the address of the vector table. The vector table contains the address of the routines to execute the user token.

    ```asm
        ORG    2070H       ; BASIC calls 2070H to load user token vector table
        MOV    DPTR,#VECTOR_TABLE
        RET                ; This RET statement is missing from the Reference manual, but
                           ; is implied by the comment that “BASIC CALLS” 2070H to load
                           ; the address of the vector table

    VECTOR_TABLE:    
        ORG     2300H      ; This location is arbitrary
        DW      RUN_CAMEL  ; Address to run for CAMEL; first table entry is Token ID 10H
    ```

5. Define the code that runs CamelForth. Since the CamelForth code is located on the EPROM decoded at address 0A000H, then our code will jump to the CamelForth Code.

    ```asm
    RUN_CAMEL:
        ORG     2400H      ; This location is arbitrary
        LJMP    0A000H     ; Jump to CamelForth EPROM code
    ```

### Expansion RAM Address Decoding

The `/OE` signal for the RAM on the Expansion PCB is decoded a little differently than the RAM on the Main Processor Board. Since the RAM is meant to be accessible in both program and data space, then the `PSEN` and `/RD` signals are ANDed together to generate `/OE`. The AND function is implemented with two NANDs, with the second NAND used to invert the result of the first NAND. Gates 3 and 4 of U4 are unused.

## References

- VCF_8031 [repo][1]
- VCF_8031 [emulator][5]
- Usagi Electric video [*An 8-Bit Computer You Can Build in an Hour!*][2]
- Usagi electric video [*Forth is an Insane Programming Language!*][3]
- BASIC-52 [Reference Manual][6]
- [hex2bin][8] program to convert the [Intel HEX][7] files to binary
  - I cloned the repo locally and compiled it with `make` on MacOS to create the hex2bin executable
- "A Tiny 80(C)32 BASIC Board" [article][11] on dos4ever.com
- CamelForth/8051 [information][13], including licensing

## License

The [CamelForth/8051][13] EPROM binary file (CAMEL51.bin) is distributed under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version. For a copy of the GNU General Public License, see <http://www.gnu.org/licenses/>.

The Expansion PCB Keyword Extension EPROM files (ExtBASIC.hex and ExtBASIC.bin) used assembly language instructions based on the sample code from the BASIC-52 [Reference Manual][6] Chapter 12. The files were then hand-generated (i.e., by looking up the hex opcode) based on the assembly language instructions. Since the files were trivial to create and based on BASIC-52 opcode tables and extension documentation, I consider these to be in the public domain.

Other files in this repository are released under what is commonly called the [MIT License][100]. See the file [`LICENSE.txt`][101] in this repository.

[1]:  https://github.com/channelmaniac/VCF_8031
[1a]: https://github.com/channelmaniac
[2]:  https://www.youtube.com/watch?v=-2FYWUkpMhk
[3]:  https://www.youtube.com/watch?v=Yl-J5BXpVng
[4]:  https://www.camelforth.com/index.php
[5]:  https://kd5tkr.github.io/8031-emulator/
[6]:  https://www.nomad.ee/micros/v12manual/index.shtml
[7]:  https://en.wikipedia.org/wiki/Intel_HEX
[8]:  https://github.com/algodesigner/hex2bin
[9]:  https://github.com/channelmaniac/VCF_8031/tree/main/Software
[10]: https://www.dos4ever.com/8031board/version_1p2_hex.HEX
[11]: https://www.dos4ever.com/8031board/8031board_klein.html
[12]: https://www.sparkfun.com/sparkfun-ftdi-basic-breakout-5v.html
[13]: https://www.camelforth.com/page.php?4
[14]: https://rocelec.widen.net/view/pdf/mbqy57f4ps/SIEMS040-1.pdf
[15]: https://github.com/channelmaniac/VCF_8031/tree/main/Expansion%20PCB
[50]: https://github.com/channelmaniac/VCF_8031/raw/refs/heads/main/Expansion%20PCB/CAMEL51.OBJ
[51]: ./CAMEL51.bin
[52]: ./ExtBASIC.hex
[53]: ./ExtBASIC.bin

[100]: https://choosealicense.com/licenses/mit/
[101]: ./LICENSE.txt
[//]: # ([200]: https://github.com/Andy4495/VCF8031-Helpful-Information)

[//]: # (This is a way to hack a comment in Markdown. This will not be displayed when rendered.)
