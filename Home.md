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