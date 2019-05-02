## Introduction
Until the [ZX Spectrum Next Kickstarter](https://www.kickstarter.com/projects/1835143999/zx-spectrum-next) delivers several thousand Nexts to backers, there aren't that many people with real hardware who can run NXtel in its native environment yet. Because the Next platform is new and still evolving, emulator support for the Next is still in development too. Currently, [_ZEsarUX_](https://github.com/chernandezba/zesarux/releases) and [_CSpect_](http://dailly.blogspot.com/2017/07/new-cspect-zx-spectrum-next-emulator.html) are the two crossplatform Windows/MacOS/Linux emulators offering Next support in varying degrees. 

For an emulator to be able to run NXtel, it needs to support the Next serial UART or the [ESP 8266-01](https://en.wikipedia.org/wiki/ESP8266) wifi module.

_ZEsarUX_ does not yet have any UART emulation.

_CSpect_ emulates the Next wifi module from version 2.7.0. See [Using NXtel in _CSpect_](https://github.com/Threetwosevensixseven/NXtel/wiki/Using-NXtel-in-CSpect) for instructions.

[_Zeus_](http://www.desdes.com/products/oldfiles/index.htm) is a fully-functional development assembler, IDE and emulator, running on Windows. It also has UART emulation in it's experimental build. See [Using NXtel in _Zeus_](https://github.com/Threetwosevensixseven/NXtel/wiki/Using-NXtel-in-Zeus) for instructions.