#Welcome to the EtherEncLib wiki!
## ENC28J60 Library for Arduino

### Another ENC28J60 library?

This is the definitive library for using ENC28J60 hardware in Arduino platform!

Full buffer compliant with Arduino Uno! No need to use Arduino MEGA for lack of memory...

EtherEncLib take for itself only 400 bytes from RAM! There is a DMA copy function, for RXTX buffer, running light, avoiding and saving Arduino's RAM!

There are three (3) large buffers, consuming 166 bytes only! And yet, you can go ahead and send Kbytes and more Kbytes of data! EtherEncLib handles copying from ENC28J60's RAM buffers for you!

EtherEncLib is the only library for ENC28J60 that relays all its power from it's internal buffer: 8K Dual Port RAM!

![ENC28J60's 8K Dual Port RAM](http://www.seriallink.com.br/lab/Arduino/enc28j60_5.jpg)

For all other libraries ENC28J60 8k Dual Port RAM feature is only used as Transmit/Receive (RXTX) buffer. Ok, 8K for TCP packet buffer?

That is not a limitation for EtherEncLib! 

### ENC28J60 Memory Usage

**Others Libraries**
How others libraries utilizes ENC28J60's RAM is shown bellow. All 8Kbytes are being used as cyclic buffer for receiveing TCP Packets. And just for that. Nothing more!

![Others Libraries ENC28J60 RAM usage](http://www.seriallink.com.br/lab/Arduino/enc28j60_6.jpg)

**EtherEncLib**
EtherEncLib by other hand, take more agressive approach and make partitions for ENC28J60's RAM space. The receiveing cyclic buffer is only 2Kbytes wide and there is 6Kbytes organized as cache buffers, saving Arduino's RAM consumption.

![EtherEncLib ENC28J60 RAM usage](http://www.seriallink.com.br/lab/Arduino/enc28j60_7.jpg)

For documentation sake, I have made following organization to enc28's 8k RAM:

1. 0H ~ 800H (2K) - RX FIFO (CYCLIC)
2. 802H ~ 1000H (2K-1byte) - TX FIFO (FLAT)
3. 1002H ~ 1401H - Socket RX Bank 0 (FLAT)
4. 1402H ~ 1801H - Socket RX Bank 1 (not used yet) (FLAT)
5. 1803H ~ 1C02H - Socket TX Bank 0 (FLAT)
6. 1C03H ~ 1FFEH - Socket TX Bank 1 (not used yet) (FLAT)

Total 8K EEPROM used ONLY by this library!

Obs: Errata 7b has lots of issues about this addresses. I have made them by the book!

Renato Aloi (May 2015)
