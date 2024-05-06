This document is based on the format of TeraTerm.

http://ttssh2.sourceforge.jp/manual/en/about/ctrlseq.html

# Modes (Standard)

| Mode No. | Mnemonic | Set (SM)                                                              | Reset (RM)                                                              |
|----------|----------|-----------------------------------------------------------------------|-------------------------------------------------------------------------|
| 2        | KAM      | Locks the keyboard.                                                   | Unlocks the keyboard.                                                   |
| 4        | IRM      | Insert mode.                                                          | Replace mode.                                                           |
| 12       | SRM      | Local echo off.                                                       | Local echo on.                                                          |
| 20       | LNM      | New line mode.                                                        | Line feed mode.                                                         |
|          |          | - Cursor moves to the first column of the next line when the terminal | - Cursor moves to the current column on the next line when the terminal |
|          |          | receives an LF, FF or VT character.                                   | receives an LF, FF or VT character.                                     |
|          |          | - New-line (Transmit) setting is changed to "CR+LF".                  | - New-line (Transmit) setting is changed to "CR".                       |
| 33       | WYSTCURM | Steady cursor.                                                        | Blinking cursor.                                                        |
| 34       | WYULCURM | Underline cursor.                                                     | Block cursor.                                                           |


# Modes (DEC/xterm specific)

| Mode No. | Mnemonic | Set (DECSET)                                                          | Reset (DECRST)                                                    |
|----------|----------|-----------------------------------------------------------------------|-------------------------------------------------------------------|
| 1        | DECCKM   | Application cursor keys.                                              | Normal cursor keys.                                               |
| 2        | DECANM   | (ignored)                                                             | Enter VT52 mode.                                                  |
| 3        | DECCOLM  | 132 column mode.                                                      | 80 column mode.                                                   |
| 4        | DECSCLM  | Smooth scrolling mode.                                                | Jump scrolling mode.                                              |
| 5        | DECSCNM  | Reverse video mode.                                                   | Normal video mode.                                                |
| 6        | DECOM    | Enable origin mode.                                                   | Disable origin mode.                                              |
|          |          | - The home cursor position is at the upper-left corner of ther        | - The home cursor position is at the upper-left corner of ther    |
|          |          | screen, with in the margins.                                          | screen.                                                           |
|          |          | - The starting point for line numbers depends on the current top      | - The starting point for line numbers independent of the margins. |
|          |          | margin setting.                                                       |                                                                   |
|          |          | - The cursor cannot move outside of the margins.                      | - The cursor can move outside of the margins.                     |
| 7        | DECAWM   | Enable autowrap mode.                                                 | Disable autowrap mode.                                            |
| 8        | DECARM   | Auto-repeat keys.                                                     | No auto-repeat keys.                                              |
| 9        | -        | Enable X10 mouse tracking. Send mouse X & Y on button press.          | Disable mouse tracking.                                           |
| 12       | -        | Blinking cursor.                                                      | Steady cursor.                                                    |
| 25       | DECTCEM  | Show cursor.                                                          | Hide cursor.                                                      |
| 30       | -        | Show scroll bar.                                                      | Hide scroll bar.                                                  |
| 38       | DECTEK   | Switch to TEK window.                                                 | Do nothing.                                                       |
| 47       | -        | Switch to alternate screen buffer.                                    | Switch to normal screen buffer.                                   |
| 66       | DECNKM   | Application keypad mode.                                              | Numeric keypad mode.                                              |
| 67       | DECBKM   | Backspace key sends BS.                                               | Backspace key sends DEL.                                          |
| 80       | DECSDM   | Sixel non-scrolling mode.                                             | Sixel scrolling mode.                                             |
| 100      | DECAAM   | Enable auto answer back mode.                                         | Disable auto answer back mode.                                    |
| 1000     | -        | Enable normal mouse tracking. Send mouse X & Y on button press and    | Disable mouse tracking.                                           |
|          |          | release.                                                              |                                                                   |
| 1001     | -        | Enable highlight mouse tracking.                                      | Disable highlight mosue tracking.                                 |
| 1002     | -        | Enable button-event mouse tracking. Essentially same as normal mouse  | Disable mouse tracking.                                           |
|          |          | tracking mode, but also reports button-motion event.                  |                                                                   |
| 1003     | -        | Enable any-event mouse tracking. Same as button-event mode, except    | Disable mouse tracking.                                           |
|          |          | that all motion events are reported, even if no mouse button is down. |                                                                   |
| 1004     | -        | Enable focus reporting mode.                                          | Disable focus reporting mode.                                     |
| 1005     | -        | Enable xterm (UTF-8) style extended mouse reporting format.           | Disable extended mouse reporting format.                          |
| 1006     | -        | Enable xterm (SGR) style extended mouse reporting format.             | Disable extended mouse reporting format.                          |
| 1015     | -        | Enable rxvt-unicode style extended mouse reporting format.            | Disable extended mouse reporting format.                          |
| 1047     | -        | Switch to alternate screen buffer.                                    | Clear screen, and switch to normal screen buffer.                 |
| 1048     | -        | Save cursor position.                                                 | Restore cursor position.                                          |
| 1049     | -        | Save cursor position, switch to alternate screen buffer, and clear    | Clear screen, switch to normal screen buffer, and restore cursor  |
|          |          | screen.                                                               | position.                                                         |
| 2004     | -        | Enable Bracketed paste mode.                                          | Disable Bracketed paste mode.                                     |
| 7700     | -        | Enable ambiguous width reporting.                                     | Disable ambiguous mouse reporting.                                |
| 8840     | TNAMB    | Treat ambiguous width characters as double-width.                     | Treat ambiguous width characters as double-width.                 |
