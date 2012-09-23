This document is based on the format of TeraTerm.

http://ttssh2.sourceforge.jp/manual/en/about/ctrlseq.html

# C0 Control Character (7bit)

 Hexadecimal  |  Mnemonic    |  Description
--------------|--------------|-----------------
0x00          | NUL          |
0x01          | SOH          |
0x02          | STX          |
0x03          | ETX          |
0x04          | EOT          |
0x05          | ENQ          |  Sends the answerback message (Default: empty).
0x06          | ACK          |
0x07          | BEL          |  Visual bell / Sound bell.
0x08          | BS           |  Moves the cursor one character position to the left.
0x09          | HT           |  Moves the cursor to the next tab stop.
0x0a          | LF           |  Cause a line feed or a new line operation, depending on the setting of line feed/new line mode.
0x0b          | VT           |  Same as LF.
0x0c          | FF           |  Same as LF.
0x0d          | CR           |  Moves the cursor to the left margin on the current line.
0x0e          | SO           |  Maps G1 character set into GL.
0x0f          | SI           |  Maps G0 character set into GL.
0x10          | DLE          |
0x11          | DC1          |
0x12          | DC2          |
0x13          | DC3          |
0x14          | DC4          |
0x15          | NAK          |
0x16          | SYN          |
0x17          | ETB          |
0x18          | CAN          |
0x19          | EM           |
0x1a          | SUB          |
0x1b          | ESC          |  Introduces an escape sequence.
0x1c          | FS           |
0x1d          | GS           |
0x1e          | RS           |
0x1f          | US           |


