Mike Dailly's [_CSpect_](http://dailly.blogspot.com/2017/07/new-cspect-zx-spectrum-next-emulator.html) emulator makes it very easy to try out NXtel. The CSpect download archive includes the NXtel client, from version 2.7 onwards.

For Windows users, the NXtel.bat file offers the easiest way to start. It will launch CSpect with the correct command line options to configure the emulator for Spectrum Next mode and to auto-start NXtel:

`CSpect.exe -sound -w2 -zxnext -mmc=.\ NXtel.nex`

Note that this command line doesn't work launching CSpect from Powershell.

CSpect can run on a Mac or Linux under Mono. In this environment, the command line needs to be adjusted to use the UNIX path separator:

`CSpect.exe -sound -w2 -zxnext -mmc=./ NXtel.nex`