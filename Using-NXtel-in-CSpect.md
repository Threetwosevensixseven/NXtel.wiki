Mike Dailly's [_CSpect_](http://dailly.blogspot.com/2017/07/new-cspect-zx-spectrum-next-emulator.html) emulator makes it very easy to try out NXtel. The _CSpect_ download archive includes the NXtel client, from version 2.7 onwards.

For Windows users, the NXtel.bat file offers the easiest way to start. It will launch _CSpect_ with the correct command line options to configure the emulator for Spectrum Next mode and to auto-start NXtel:

`CSpect.exe -sound -w2 -zxnext -mmc=.\ NXtel.nex`

Note that this command line doesn't work launching _CSpect_ from Powershell.

_CSpect_ can run on a Mac or Linux under Mono. In this environment, the command line needs to be adjusted to use the UNIX path separator:

`Mono CSpect.exe -sound -w2 -zxnext -mmc=./ NXtel.nex`

The _CSpect_ archive does not contain a NXtel.cfg file, but one will be created automatically upon first use.

## Navigation

Under _CSpect_, the Symbol-Shift key is mapped to the <kbd><</kbd> key on a standard keyboard. To enter the "*" character you press <kbd><</kbd> + <kbd>B</kbd> (B being the key upon which the asterisk character appears on the classic Spectrum keyboard). Under Windows at least, the right Shift key is also an alias for Symbol-Shift.

As when using NXtel on a Spectrum Next, the <kbd>Enter</kbd> key will send the "#" character required at the end of the familiar *000# sequence.

| Keystroke | Action |
| --- | --- |
| <kbd><</kbd> + <kbd>B</kbd> | Type "*" |
| <kbd>Right-shift</kbd> + <kbd>B</kbd> | Type "*" |
| <kbd>Enter</kbd> | Next page / "#" |
| <kbd>Left-Shift</kbd> + <kbd>Space</kbd> | Disconnect and return to menu |

See also: [Running NXtel on an Emulator](https://github.com/Threetwosevensixseven/NXtel/wiki/Running-NXtel-On-An-Emulator)