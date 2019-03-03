## NXtel Questions

### What is NXtel?
NXtel is a complete videotex BBS system using teletext graphics, designed to be used by modern, retro and mobile devices. We provide a dedicated client for the [ZX Spectrum Next](https://www.specnext.com/about/), a server, and a page manager for creating and editing content.   

### How do I use NXtel with a ZX Spectrum Next?
Follow the installation instructions for the most recent release on the [NXtel Releases](https://github.com/Threetwosevensixseven/NXtel/releases/latest) page.

### How do I use NXtel without a Spectrum Next?
Right now, the easiest way it to use Richard T Russell's BBC BASIC for SDL2.0 Telstar client, which runs on Windows, Mac OS, linux, android and ioS. Follow the instructions [here](https://github.com/Threetwosevensixseven/NXtel/wiki/Using-NXtel-On-Windows,-MacOS,-Linux,-Android-Or-IOS).

### How do I get my ZX Spectrum Next online?
You need an [ESP 8266-01](https://en.wikipedia.org/wiki/ESP8266) wifi module. If you backed the Spectrum Next Plus, Accelerated, Yours Truly or Ultimate tiers of the [Kickstarter campaign](https://www.kickstarter.com/projects/1835143999/zx-spectrum-next), your Next will be fitted with an ESP module.

Otherwise, you should purchase an ESP 8266-01 module immediately. But don't worry, they're very cheap. If you don't mind waiting for them to be arrive from China, they can be bought [from eBay](https://www.ebay.co.uk/sch/i.html?_sop=2&LH_BIN=1&_from=R40&_sacat=0&_nkw=esp8266+esp01+serial+wifi+wireless+transceiver&_blrs=spell_check) for less than £1.50, with free shipping. They can also be obtained next-day from [Amazon Prime](https://www.amazon.co.uk/s/ref=sr_st_price-asc-rank?keywords=ESP8266+ESP-01S+Serial+WIFI+Wireless+Transceiver+Module&fst=as%3Aoff&rh=i%3Aaps%2Ck%3AESP8266+ESP-01S+Serial+WIFI+Wireless+Transceiver+Module%2Cp_76%3A419158031&qid=1551569730&sort=price-asc-rank), if you can't wait that long.

If you have a hobbyist mentality, I also recommend you buy an [ESP-01 USB adaptor](https://www.ebay.co.uk/sch/i.html?_from=R40&_sacat=0&LH_BIN=1&_sop=2&_nkw=esp-01%20usb&rt=nc&LH_PrefLoc=2&_trksid=p2045573.m1684). Although sold as programmer adaptors, these also allow you to use or talk to an ESP-01 directly from your PC, which can be very useful for troubleshooting.

### Can I run NXtel in an emulator?
Right now, neither the [ZEsarUX](https://github.com/chernandezba/zesarux) nor [CSpect](http://dailly.blogspot.com/2019/02/cspect-223.html) emulators support emulation of the ESP-01 wifi module. However, recent versions of the [Zeus](http://www.desdes.com/products/oldfiles/) development emulator will talk to a physical ESP plugged into a USB support. A monochrome version of NXtel will run inside Zeus, and in fact this is how NXtel is primarily developed. 

Watch for an article explaining how to run NXtel inside Zeus soon.

### Why do I get a core version error message loading NXtel?
NXtel requires the Next core to be version 2.00.26 or higher. The loader will tell you if your core is too old. To update the core, follow the update instructions at the [Latest Distro](https://www.specnext.com/latestdistro/) page.

### Why does my NXtel crash during loading, or refuse to load?
NXtel requires a recent copy of the `.nexload` dot command to run. If NXtel doesn't run on your machine, copy [this](https://gitlab.com/thesmog358/tbblue/raw/master/dot/NEXLOAD?inline=false) file below to the `c:/DOT` directory, then try to run NXtel again.

### Why does NXtel sometimes freeze up?
If you have a Real Time Clock (RTC) fitted to your Next, NXtel also requires a recent copy of `RTC.SYS`. Copy [this](https://gitlab.com/thesmog358/tbblue/raw/master/nextzxos/RTC.SYS?inline=false) file to the `c:/NextZXOS` directory, then try to run NXtel again.

Of course it could also be a bug! NXtel is still in development, so please create a [new GitHub issue](https://github.com/Threetwosevensixseven/NXtel/issues) or find me in the [ZX Spextrum Next](https://www.facebook.com/groups/specnext/) Facebook group.

### What's the difference between NXtel's TEST and WENDY servers?

### How do I connect to other servers?

### How do I edit the list of servers in NXtel?

### What is telesoftware?

### How do I download telesoftware?

### Can I log into NXtel securely?

### Is there a version of NXtel for the 48K or 128K ZX Spectrum?

### Why no attribute clash?

### How fast can NXtel run and download data?

### Can I use NXtel with esxDOS instead of NextZXOS?

### What's the difference between NXtel, ViewData, videotex, teletext and a BBS?

### Why is it called NXtel?

### What is the NXtel Client?

### What is the NXtel Server?

### What is the NXtel Page Manager?

### Can I or my retro group run our own NXtel server?

### Why server operating system is NXtel hosted on?

### Why language is the NXtel client written in?

### Does NXtel support other languages?

### How can I get involved with creating content pages on NXtel?

### How can I get involved with developing NXtel?

### Is NXtel open source?

## ESP-8266-01 Questions

### What is the ESP 8266-01 wifi module?

### How is the ESP supported on the ZX Spectrum Next?

### How can I use the ESP in my own projects?

### How can I monitor or debug ESP wifi traffic?

### Can I update the firmware on my ESP?

## General Questions

### I know about the ZX Spectrum, but what is the Spectrum Next?

### What is TELSTAR?

### What is Tetrachloromethane?

### Can I use the NXtel teletext renderer or INI file parser in my own projects?




