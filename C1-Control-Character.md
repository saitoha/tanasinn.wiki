This document is based on the format of TeraTerm.

http://ttssh2.sourceforge.jp/manual/en/about/ctrlseq.html

# C1 Control Character

Hexadecimal   | Equivalent 7-bit control  | Mnemonic  | Description
--------------|---------------------------|-----------|------------
0x80          |                           | PAD       |
0x81          |                           | HOP       |
0x82          |                           | BPH       |
0x83          |                           | NBH       |
0x84          | ESC D                     | IND       | Moves the cursor down one line in the same column.
0x85          | ESC E                     | NEL       | Moves the cursor to the first position on the next line.
0x86          |                           | SSA       |
0x87          |                           | ESA       |
0x88          | ESC H                     | HTS       | Sets a horizontal tab stop at the column where the cursor is.
0x89          |                           | HTJ       |
0x8a          |                           | VTS       |
0x8b          |                           | PLD       |
0x8c          |                           | PLU       |
0x8d          | ESC M                     | RI        | Moves the cursor up one line in the same column.
0x8e          | ESC N                     | SS2       | Temporarily maps the G2 character set into GL or GR, for the next graphic character.
0x8f          | ESC O                     | SS3       | Temporarily maps the G3 character set into GL or GR, for the next graphic character.
0x90          | ESC P                     | DCS       | Device Control String. Introduces a DCS Sequence.
0x91          |                           | PU1       |
0x92          |                           | PU2       |
0x93          |                           | STS       |
0x94          |                           | CCH       |
0x95          |                           | MW        |
0x96          |                           | SPA       |
0x97          |                           | EPA       |
0x98          | ESC X                     | SOS       | Start of string. Introduces a SOS Sequence.
0x99          |                           | SGCI      |
0x9a          |                           | SCI       |
0x9b          | ESC [                     | CSI       | Contros Sequence Introducer. Intruduces a CSI Sequence.
0x9c          | ESC \                     | ST        | String terminator. Ends a DCS, SOS, OSC, PM and APC sequence.
0x9d          | ESC ]                     | OSC       | Operating System Command. Introduces a OSC Sequence.
0x9e          | ESC ^                     | PM        | Privacy Message. Introduces a PM Sequence.
0x9f          | ESC _                     | APC       | Application Program Command. Introduces a APC Sequence.


