This document is based on the format of TeraTerm.

http://ttssh2.sourceforge.jp/manual/en/about/ctrlseq.html

# CSI Sequence

Sequence                          | Mnemonic          | Description
----------------------------------|-------------------|----------------------------------------------------------------------------------------------------------------------
CSI Ps @                          | ICH               | Insert Ps space (SP) characters starting at the cursor position. The default value of Ps is 1.
CSI Ps A                          | CUU               | Moves cursor up Ps lines in the same column. The default value of Ps is 1.
CSI Ps B                          | CUD               | Moves cursor down Ps lines in the same column. The default value of Ps is 1.
CSI Ps C                          | CUF               | Moves cursor to the right Ps columns. The default value of Ps is 1.
CSI Ps D                          | CUB               | Moves cursor to the left Ps columns. The default value of Ps is 1.
CSI Ps E                          | CNL               | Moves cursor to the first column of Ps-th following line. The default value of Ps is 1.
CSI Ps F                          | CPL               | Moves cursor to the first column of Ps-th preceding line. The default value of Ps is 1.
CSI Ps G                          | CHA               | Moves cursor to the Ps-th column of the active line. The default value of Ps is 1.
CSI Ps1 ; Ps2 H                   | CUP               | Moves cursor to the Ps1-th line and to the Ps2-th column. The default value of Ps1 and Ps2 is 1.
CSI Ps I                          | CHT               | Moves cursor to the Ps tabs forward. The default value of Ps is 1.
CSI Ps J                          | ED                | Erase in display. The default value of Ps is 0.
                                  |                   | Ps = 0      Erase from cursor through the end of the display.
                                  |                   |    = 1      Erase from the beginning of the display through the cursor.
                                  |                   |    = 2      Erase the complete of display.
CSI Ps K                          | EL                | Erase in line. The default value of Ps is 0.
                                  |                   | Ps = 0      Erase from the cursor through the end of the line.
                                  |                   |    = 1      Erase from the beginning of the line through the cursor.
                                  |                   |    = 2      Erase the complete of line.
CSI Ps L                          | IL                | Inserts Ps lines, stgarting at the cursor. The default value of Ps is 1.
CSI Ps M                          | DL                | Deletes Ps lines in the scrolling region, starting with the line that has the cursor. The default value of Ps is 1.
CSI Ps P                          | DCH               | Deletes Ps characters from the cursor position to the right. The default value of Ps is 1.
CSI Ps S                          | SU                | Scroll up Ps lines. The default value of Ps is 1.
CSI Ps T                          | SD                | Scroll down Ps lines. The default value of Ps is 1.
CSI Ps X                          | ECH               | Erase Ps characters, from the cursor position to the right. The default value of Ps is 1.
CSI Ps Z                          | CBT               | Moves cursor to the Ps tabs backward. The default value of Ps is 1.
CSI Ps `                          | HPA               | Moves cursor to the Ps-th column of the active line. The default value of Ps is 1.
CSI Ps a                          | HPR               | Moves cursor to the right Ps columns. The default value of Ps is 1.
CSI Ps c                          | DA                | Primary Device Attribute. The default value of Ps is 0.
                                  |                   | Ps = 0    Asks for the terminal`s architectural class and basic attributes.
                                  |                   | Response: Depends the Terminal ID setting.
CSI Ps d                          | VPA               | Move to the corresponding vertical position (line Ps) of the current column. The default value of Ps is 1.
CSI Ps e                          | VPR               | Moves cursor down Ps lines in the same column. The default value of Ps is 1.
CSI Ps1 ; Ps2 f                   | HVP               | Moves cursor to the Ps1-th line and to the Ps2-th column. The default value of Ps1 and Ps2 is 1.
CSI Ps g                          | TBC               | Clears the tab stop. The default value of Ps is 0.
                                  |                   | Ps = 0      Clears the tab stop at the cursor.
                                  |                   |    = 3      Clears all tab stops.
CSI Pm h                          | SM                | Sets mode. (See Modes (Standard))
CSI Ps j                          | HPB               | Moves cursor to the left Ps columns. The default value of Ps is 1.
CSI Ps k                          | VPB               | Moves cursor up Ps lines in the same column. The default value of Ps is 1.
CSI Pm l                          | RM                | Resets mode. (See Modes (Standard))
CSI Pm m                          | SGR               | Select character attributes. The default value of Pm is 0. (See Character Attributes.)
CSI Ps n                          | DSR               | Reports device status.
                                  |                   | Ps = 5      Requests the terminal`s operation status report. Always returns "CSI 0 n" (Terminal ready).
                                  |                   |             Response: CSI s n
                                  |                   |             s = 0    Terminal ready.
                                  |                   |    = 6      Requests cursor position report.
                                  |                   |             Response: CSI r ; c R
                                  |                   |               r    Line number.
                                  |                   |               c    Column number.
CSI Ps1 ; Ps2 r                   | DECSTBM           | Sets top and bottom margin.
             (>)                  |                   | Ps1    Line number for the top margin.
                                  |                   |        The default value is 1.
                                  |                   | Ps2    Line number for the bottom margin.
                                  |                   |        The default value is current number of lines per screen.
CSI s                             | SCP               | Save cursor position. Same as DECSC.
CSI Ps1 ; Ps2 ; Ps3 t             | (DECSLPP)         | Window manipulation.
                                  |                   | Ps1 =  1    De-iconify window.
                                  |                   |     =  2    Minimize window.
                                  |                   |     =  3    Move window to [Ps2, Ps3].
                                  |                   |     =  4    Resize window to height Ps2 pixels and width Ps3 pixels.
                                  |                   |     =  5    Raise the window to the top of the stacking order.
                                  |                   |     =  6    Lower the window to the bottom of the stacking order.
                                  |                   |     =  7    Refresh window.
                                  |                   |     =  8    Resize window to Ps2 lines and Ps3 columns.
                                  |                   |     =  9    Change maximize state of window.
                                  |                   |             Ps2 = 0    Restore maximized window.
                                  |                   |                 = 1    Maximize window.
                                  |                   |     = 11    Reports window state.
                                  |                   |             Response: CSI s t
                                  |                   |               s = 1    Normal. (non-iconified)
                                  |                   |                 = 2    Iconified.
                                  |                   |     = 13    Reports window position.
                                  |                   |             Response: CSI 3 ; x ; y t
                                  |                   |               x    X position of window.
                                  |                   |               y    Y position of window.
                                  |                   |     = 14    Reports window size in pixels.
                                  |                   |             Response: CSI 4 ; y ; x t
                                  |                   |               y    Window height in pixels.
                                  |                   |               x    Window width in pixels.
                                  |                   |     = 18    Reports terminal size in characters.
                                  |                   |             Response: CSI 8 ; y ; x t
                                  |                   |               y    Terminal height in characters. (Lines)
                                  |                   |               x    Terminal width in characters. (Columns)
                                  |                   |     = 19    Reports root window size in characters.
                                  |                   |             Response: CSI 9 ; y ; x t
                                  |                   |               y    Root window height in characters.
                                  |                   |               x    Root window width in characters.
                                  |                   |     = 20    Reports icon label.
                                  |                   |             Response: OSC L title ST
                                  |                   |               title    icon label. (window title)
                                  |                   |     = 21    Reports window title.
                                  |                   |             Response: OSC l title ST
                                  |                   |               title    Window title.
CSI u                             | RCP               | Restore cursor position. Same as DECRC.
CSI = Ps c                        | DA3 (Tertiary DA) | Tertiary Device Attribute. The default value of Ps is 0.
                                  |                   | Ps = 0      Tertiary Device Attribute request.
                                  |                   |             Response: DCS ! | dddddddd ST
                                  |                   |               dddddddd  Terminal Unique ID
CSI > Ps c                        | DA2 (Secondary DA)| Secondary Device Attribute. The default value of Ps is 0.
                                  |                   | Ps = 0      Secondary Device Attribute request.
CSI ? Ps J                        | DECSED            | Selective erase in display. DECSED only erase characters defined as erasable by the DECSCA control function. The default value of Ps is 0.
                                  |                   | Ps = 0      Erase from cursor through the end of the display.
                                  |                   |    = 1      Erase from the beginning of the display through the cursor.
                                  |                   |    = 2      Erase the complete of display.
CSI ? Ps K                        | DECSEL            | Selective erase in line. DECSEL only erase characters defined as erasable by the DECSCA control function. The default value of Ps is 0.
                                  |                   | Ps = 0      Erase from the cursor through the end of the line.
                                  |                   |    = 1      Erase from the beginning of the line through the cursor.
                                  |                   |    = 2      Erase the complete of line.
CSI ? Pm h                        | DECSET            | Sets DEC/xterm specific mode. (See Modes (DEC/xterm specific).)
CSI ? Pm l                        | DECRST            | Resets DEC/xterm specific modes. (See Modes (DEC/xterm specific).)
CSI ? Ps n                        | DECDSR            | Reports device status.
                                  |                   | Ps = 55     Reports locator device status. Always returns "CSI ? 50 n" (Locator ready).
                                  |                   |             Response: CSI ? s n
                                  |                   |               s = 50    Locator ready.
CSI Ps SP q                       | DECSCUSR          | Sets cursor style. The default value of Ps is 0.
                                  |                   | Ps = 0,1    Block cursor / Blink
                                  |                   |    = 2      Block cursor / Steady
                                  |                   |    = 3      Underline cursor / Blink
                                  |                   |    = 4      Underline cursor / Steady
                                  |                   |    = 5      Vertical line cursor / Blink
                                  |                   |    = 6      Vertical line cursor / Steady
CSI ! p                           | DECSTR            | Soft reset
CSI Ps1 ; Ps2 " p                 | DECSCL            | Select terminal's conformance level.
                                  |                   | Ps1 = 61    VT-Level 1 (VT100 mode)
                                  |                   |     = 62    VT-Level 2 (VT200 mode)
                                  |                   |     = 63    VT-Level 3 (VT300 mode)
                                  |                   |     = 64    VT-Level 4 (VT400 mode)
                                  |                   |     = 65    VT-Level 5 (VT500 mode)
                                  |                   | 
                                  |                   | Ps2 = 0     8 bit mode (S8C1T)
                                  |                   |     = 1     7 bit mode (S7C1T)
                                  |                   |     = 2     8 bit mode (S8C1T)
CSI Ps " q                        | DECSCA            | Select character protection attribute. Selective erase control functions (DECSED, DECSEL and DECSERA) can only erase characters defined as erasable.
                                  |                   | Ps = 0      Not protected. DECSED, DECSEL and DECSERA can erase characters.
                                  |                   |    = 1      Protected. DECSED, DECSEL and DECSERA cannot erase characters.
                                  |                   |    = 2      Same as 0.
CSI Ps1 ; Ps2 ; Ps3 ; Ps4 $ z     | DECERA            | Erase rectangular area. The default value of Ps1 - Ps4 is current cursor position.
                                  |                   | Ps1   Top-line border.
                                  |                   | Ps2   Left-column border.
                                  |                   | Ps3   Bottom-line border.
                                  |                   | Ps4   Right-column border.
CSI Ps1 ; Ps2 ; Ps3 ; Ps4 $ {     | DECSERA           | Selective erase rectangular area. DECSERA only erase characters defined as erasable by the DECSCA control function. The default value of Ps1 - Ps4 is current cursor position.
                                  |                   | Ps1   Top-line border.
                                  |                   | Ps2   Left-column border.
                                  |                   | Ps3   Bottom-line border.
                                  |                   | Ps4   Right-column border.
CSI Ps1 ; Ps2 ' z                 | DECELR            | DEC locator reporting mode.
                                  |                   | Ps1 = 0     Disable locator report.
                                  |                   |     = 1     Enable locator report.
                                  |                   |     = 2     One shot (allow one report, then disable).
                                  |                   | Ps2 = 0     Character mode. Same as 2.
                                  |                   |     = 1     Pixel mode. Reporting unit is device physical pixels.
                                  |                   |     = 2     Character mode. Reporting unit is character cells.
CSI Pm ' {                        | DECSLE            | Select the locator event.
                                  |                   | Pm = 0      Disable button up/down events, Disable filter rectangle.
                                  |                   |    = 1      Enable button down event.
                                  |                   |    = 2      Disable button down event.
                                  |                   |    = 3      Enable button up event.
                                  |                   |    = 4      Disable button up event.
CSI ' |                           | DECRQLP           | Requests locator report.
                                  |                   | Response: CSI Pe ; Pb ; Pr ; Pc ; Pp & w
                                  |                   | Pe: Event code.
                                  |                   | Pe =  0    Received a locator report request (DECRQLP), but the locator is unavailable.
                                  |                   |    =  1    Received a locator report request (DECRQLP).
                                  |                   |    =  2    Left button down.
                                  |                   |    =  3    Left button up.
                                  |                   |    =  4    Middle button down.
                                  |                   |    =  5    Middle button up.
                                  |                   |    =  6    Right button down.
                                  |                   |    =  7    Right button up.
                                  |                   |    =  8    Button 4 down. (not supported)
                                  |                   |    =  9    Button 4 up. (not supported)
                                  |                   |    = 10    Locator outside filter rectangle.
                                  |                   | 
                                  |                   | Pb: Button code, ASCII decimal 0-15 indicating which buttons are down if any.
                                  |                   |     The state of the four buttons on the locator correspond to the low four
                                  |                   |     bits of the decimal value, "1" means button depressed.
                                  |                   |   1    Right button.
                                  |                   |   2    Middle button.
                                  |                   |   4    Left button.
                                  |                   |   8    Button 4. (not supported)
                                  |                   | 
                                  |                   | Pr: Row coordinate.
                                  |                   | 
                                  |                   | Pc: Column coordinate.
                                  |                   | 
                                  |                   | Pp: Page. Always 1.
CSI ? Ps r                        | XT_REST           | Restore DEC modes.
CSI ? Ps s                        | XT_SAVE           | Save DEC modes.
CSI Ps $ p                        | DECRQM            | Request ANSI mode state.
CSI ? Ps $ p                      | DECRQM            | Request DEC mode state.
CSI Ps SP ~                       | DECTME            | Select a terminal emulation mode.
CSI Ps * y                        | DECRQCRA          | Request Checksum of Rectangular Area.
CSI Ps y                          | DECTST            | Invoke Confidence Test.
CSI Ps $ w                        | DECRQPSR          | Request Presentation State Report.
CSI Ps x                          | DECREQTPARM       | Request Terminal Parameters.
CSI & u                           | DECRQUPSS         | Request User-Preferred Supplemental Set,
                                  |                   | Reply: DCS 1 ! u A ST
CSI Ps SP @                       | SL                | Scroll Left.
CSI Ps SP A                       | SR                | Scroll Right.
CSI Ps b                          | REP               | Repeat the preceding graphic character.
CSI ? Ps W                        | DECST8C           | Set a tab stop at every eight columns starting with column 9.
CSI > Ps T                        | XT_TITLEMODE      | Select a title mode.


