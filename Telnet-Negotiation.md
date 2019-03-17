```
; Upon initial connection:  
Client: IAC DO NEW-ENVIRON (Express willingness to receive vars from server)  
Client: IAC WILL NEW-ENVIRON (Express willingness to send vars to server)

; In reply:  
Server: IAC WILL NEW-ENVIRON (Confirm willingness to send vars to client)   
Server: IAC DO NEW-ENVIRON (Confirm willingness to receive vars from client)  
Server: IAC SB NEW-ENVIRON SEND USERVAR IAC SE (request all uservars from client)  

; In reply:  
Client: IAC SB NEW-ENVIRON SEND USERVAR IAC SE (request all uservars from server)  
Client: IAC SB NEW-ENVIRON IS  
    USERVAR "RTC" VALUE "1"  
    USERVAR "DOM" VALUE "16"   
    USERVAR "GUID" VALUE "4FE6C154-2025-4E5B-8460-706C85CB7D33"  
IAC SE  
; RTC=1 causes server to send Date, Time, Year changes as the page layout requires. All three are in zero-padded “NNN” format, where NNN equals X+(Y*40) and X and Y are the zero-based coordinates to display the variable at.  
; Client is expected to display Date in “ddd dd MM”format, Time in “HH:mm:ss” format, and year in “yyyy” format. Format variations can be made by the client provided the widths remain the same, with space padding if necessary.  
: Server will no longer pre-populate Date, Time or Year with server timezone values until RTC=0 is sent by the client.  
; When server sends Date, Time or Year with no VALUE, client is expected to suppress display until a VALUE is later sent.  
; DOM (day of month in “NN” format) causes server to immediately send the corresponding DOW (day of week Sun=“0”..Sat=“6”). If close to midnight in the client timezone, the client must adjust DOW based on the timestamp when DOM was sent. If server and client are more than 1 day apart, client may make best guess or suppress DOW display.  

; In reply, before Welcome page  
Server: IAC SB NEW-ENVIRON IS   
    USERVAR "Date" VALUE "864"   
    USERVAR "Time" VALUE "831"   
    USERVAR "Year" VALUE "875"  
    USERVAR "DOW" VALUE "7"  
    USERVAR "GUID" VALUE "98897F57-4815-42D2-BAE5-39950D6A30BB"  
IAC SE  
;Then send Welcome page  

; In reply:
Client: IAC SB NEW-ENVIRON IS  
    USERVAR "GUID" VALUE "4FE6C154-2025-4E5B-8460-706C85CB7D33"  
IAC SE  

; Later, reposition date and time and disable year  
Server: IAC SB NEW-ENVIRON INFO   
    USERVAR "Date" VALUE "008"  
    USERVAR "Time" VALUE "033"   
    USERVAR "Year"  
IAC SE  
; Then send page  

; Later, disable date and time  
Server: IAC SB NEW-ENVIRON INFO  
    USERVAR "Date"  
    USERVAR "Time"  
IAC SE  
; Then send page  
```