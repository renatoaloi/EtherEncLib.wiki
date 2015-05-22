## Revision History

### Initial version (actual master branch)

Description :: HTTP 1.0/1.1 GET/POST Listener for web browsing integration.

- What DO you get?
  - ARP and ICMP treatment
  - HTTP GET and POST action over TCP-IP
  - Very responsive engine, and very fast!
  - HTTPd engine with "One Way" implementation
    - One way flow = SYS..ACK..PUSH..FIN
  - Possible to send various PUSH statments trhough print() function
    - SYS..ACK..PUSH1..PUSH2..PUSH3..PUSHn..FIN
  - Avoid the limit imposed by others ENC28J60 libraries
    - Other libs sends all data in one TCP PUSH packet, need large buffer
    - EtherEncLib.h sends data in little chunks, NO need large buffer
  - available(), print() and close() functions makes easy
      coding and "thinking outside the box"
  - getParams() extracts the command line parameters ex:
      http://192.168.1.25/?param1=0.231&param2=0.34
      will result: ?param1=0.231&param2=0.34
  - Timered loops to avoid get stucked waiting a client response

- What do you NOT get!
  - This is a very limited implementation of TCP-IP protocol
    - Do not expect implementations like FTP, SMTP, etc
    - Only one aspect of TCP/HTTP service was implemented
  - OK! by Renato Aloi and SKA, May 2015
  - Faulty handle for diferent Source ports
    - The system will only handle one source port incomming connection
    - Other request arriving from other ports will be handled only at end of current request
    - Only FIN+ACK arriving from other ports will be handled
  - UDP NOT implemented

### REV 3 - actual enc28coremerge branch

- New version! Now using Enc28CoreLib! 
    See new version at enc28coremerge branch! https://github.com/renatoaloi/EtherEncLib/tree/enc28coremerge 
- New Commit with HTTP POST implemented!

### Contributions Made by SKA

- HTTP POST treatment
- Code organization for GET treatment, also
- SPI code enhancements
- Lots of Bug corrections
- New read() function that deals with PROGMEM strings

### REV 3.1

- Consolidating SKA contribuitions
- Finishing Enc28J60's 8K RAM TX Buffer for saving Arduino's RAM
- Refactoring all print(), write() and send() functions to take advantage of ENC28J60's RAM.
- Changes at DMACopy() function to accommodate TX buffer copying
- New function to put TX end pointers at correct position, after DMA copying.
