This document is based on the format of TeraTerm.

http://ttssh2.sourceforge.jp/manual/en/about/ctrlseq.html

# DCS Sequence

Sequence                                          | Mnemonic         | Description
--------------------------------------------------|------------------|------------------------------------------------------------------------------------------
DCS $ q Pt ST                                     | DECRQSS          | Request selection or setting.
                                                  |                  | Pt: the setting that the host asks about.
                                                  |                  | Pt = m    SGR
                                                  |                  |    = r    DECSTBM
                                                  |                  |    = "p   DECSCL
                                                  |                  |    = "q   DECSCA
                                                  |                  |    = SP q DECSCUSR
                                                  |                  | 
                                                  |                  | Response: DCS Ps $ r Pt ST
                                                  |                  | Ps = 0    Valid request.
                                                  |                  |           Pt indicates the current setting of a valid control function
                                                  |                  |           that the host asked about. 
                                                  |                  |           Pt consists of all the characters in the control function,
                                                  |                  |           except the CSI or ESC [ introducer characters.
                                                  |                  |    = 1    Invalid request. Does not send Pt.
DCS Pfn;Pcn;Pe;Pcmw;Pw;Pt;Pcmh;Pcss;Dscs{ ... ST  | DECDLD           | 
DCS Pm q ... ST                                   | Sixel            |
DCS + q ... ST                                    | Termcap Request  |


# OSC Sequence

Format

OSC Ps ; Pt ST
OSC Ps ; Pt BEL

Ps        | Mnemonic  | Description
----------|-----------|------------------------------------------------------------------------------------------
0,2       | -         | Change window title to Pt.
4         | -         | Change color.
          |           | Pt = c ; spec
          |           | Change color number c to the color specified by spec.
          |           | spec accepts following formats.
          |           | rgb:r/g/b
          |           | rgb:rr/gg/bb
          |           | rgb:rrr/ggg/bbb
          |           | rgb:rrrr/gggg/bbbb
          |           | #rgb
          |           | #rrggbb
          |           | #rrrgggbbb
          |           | #rrrrggggbbbb
9         | -         | Display notification message (Growl is required in Mac OSX).
10        | -         | Change VT Window's text foreground color to Pt. Format of Pt is same as OSC 4's spec.
11        | -         | Change VT Window's text background color to Pt. Format of Pt is same as OSC 4's spec.
12        | -         | Change cursor color to Pt. Format of Pt is same as OSC 4's spec.
52        | -         | Clipboard access.
          |           | Pt = Pc ; Pd
          |           | Change the contents of clipboard Pc to Pd.
          |           | Pc: ignored.
          |           | Pd: new clipboard contents. encoded in base64.
          |           | If Pd is "?", terminal returns OSC 52
104       | -         | Reset text color.
110       | -         | Reset foreground color.
111       | -         | Reset background color.
112       | -         | Reset cursor color.


# SOS Sequence

Format

SOS Pt ST

tanasinn implements no SOS functions; Pt is ignored.


# PM Sequence

Format

PM Pt ST

tanasinn implements no PM functions; Pt is ignored.


# APC Sequence

Format

APC Pt ST

tanasinn implements no APC functions; Pt is ignored.

