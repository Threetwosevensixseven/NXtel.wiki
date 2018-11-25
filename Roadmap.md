# Client
* ~Conceal/reveal~   
* RTC onscreen   
* Out-of-band server communication  
* Progressive enhancements (time, timezone)  
* Logins  
* Telesoftware autolaunching  
* ~Status icons~  
* Connection timeouts  
* Page retrieval timeouts  
* Partial frame rendering for multiple +IPD packets  
* Network settings menu:  
  * ESP connection wizard  
  * ESP reset  
  * ESP baudrate auto-sensing  
  * ESP baudrate changing  
* Writing and sending mailbox messages  
* Receiving and viewing mailbox messages  
* Specify connect ID on commandline startup
* Specify server and port on commandline startup
* `nxtel://www.xxx.yyy.zzz:port` support
* Help  
* `* PageNo ENTER` keyboard feedback at the top of the screen, like Teletext
* Bufferedkeyboard entry mode between when `*` and `ENTER` are pressed, allowing for backspace before sending to server
* ~Keyboard beep feedback (tritone depending on shift keys)~
* Move to `.nex` or `.dotn` app format, instead of `.sna`

# Server
* Out-of-band client communication  
* RSS feed dynamic pages  
* Logins  
* User-specific content  
* _Hidden_ flag. Allows secret pages like treasure hunts etc.
* Plugin system for retrieving external content  
* Gateways: 
  * Telstar
  * IRATA.ONLINE
  * MUFF
  * telnet
  * email  

# Page Manager
* User-specific content  
* Mailbox management  
* Page range responsibility for page editors  
* _Published_ flag. Allows WIP to be hidden from other page managers.
* _Hidden_ flag. Allows secret pages like treasure hunts etc.
* Writing and sending mailbox messages  
* Receiving and viewing mailbox messages  
* User directory ands permissions system  

# Tools
* Encode pages for static content serving  
* Telesoftware network installer  

# Docs
* Running NXtel on an Emulator (wiki)
* Connecting to NXtel from TELSTAR BBC BASIC client (wiki)
* Page Manager Guide (wiki)
* Add documentation as online NXtel pages
