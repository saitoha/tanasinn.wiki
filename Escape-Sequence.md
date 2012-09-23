This document is based on the format of TeraTerm.

http://ttssh2.sourceforge.jp/manual/en/about/ctrlseq.html

# Escape Sequence

Sequence      |                        |
--------------|------------------------|---------------------------------------------------------------------------------------------
ESC 7         | DECSC                  | Save the following items.
              |                        | Cursor position
              |                        | Character attributes (SGR)
              |                        | GL and GR state
              |                        | Wrap flag
              |                        | Origin mode state
              |                        | Selective erase attribute (DECSCA)
              |                        | Any single SS2 or SS3 functions sent
ESC 8         | DECRC                  | Restores the terminal to the state saved by the save cursor (DECSC) function. 
ESC >         | DECKPAM/DECPAM         | Using Application Keypad Mode.
ESC =         | DECKPNM/DECPNM         | Using Normal Keypad Mode.
ESC D         | IND                    | Moves the cursor down one line in the same column.
ESC E         | NEL                    | Moves the cursor to the first position on the next line. 
ESC H         | HTS                    | Sets a horizontal tab stop at the column where the cursor is.
ESC M         | RI                     | Moves the cursor up one line in the same column.
ESC N         | SS2                    | Temporarily maps the G2 character set into GL or GR, for the next graphic character.
ESC O         | SS3                    | Temporarily maps the G3 character set into GL or GR, for the next graphic character.
ESC P         | DCS                    | Device Control String. Introduces a DCS Sequence.
ESC X         | SOS                    | Start of string. Introduces a SOS Sequence.
ESC Z         | DECID                  | Reports a Terminal ID.
ESC [         | CSI                    | Control Sequence Introducer. Introduces a CSI Sequence.
ESC \         | ST                     | String terminator. Ends a DCS, SOS, OSC, PM and APC sequence.
ESC ]         | OSC                    | Operating System Command. Introduces a OSC Sequence.
ESC ^         | PM                     | Privacy Message. Introduces a PM Sequence.
ESC _         | APC                    | Application Program Command. Introduces a APC Sequence.
ESC c         | RIS                    | Terminal Full Reset.
ESC g         | -                      | Visible Bell.
ESC n         | LS2                    | Maps G2 character set into GL.
ESC o         | LS3                    | Maps G3 character set into GL.
ESC |         | LS3R                   | Maps G3 character set into GR.
ESC }         | LS2R                   | Maps G2 character set into GR.
ESC ~         | LS1R                   | Maps G1 character set into GR.
ESC SP F      | S7C1T                  | 7-bit control mode.
ESC SP G      | S8C1T                  | 8-bit control mode.
ESC #3        | DECDHL                 |
ESC #4        | DECDHL                 |
ESC #5        | DECSWL                 |
ESC #6        | DECDWL                 |
ESC # 8       | DECALN                 | Fills the complete screen area with 'E'. 
ESC $         |                        | TODO:
ESC (         |                        | Select Character Set G0
ESC )         |                        | Select Character Set G1
ESC *         |                        | Select Character Set G2
ESC +         |                        | Select Character Set G3
ESC %@        |                        |
ESC %G        |                        |
ESC SP F      |                        |
ESC SP G      |                        |

