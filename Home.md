#Welcome to the EtherEncLib wiki!
## ENC28J60 Library for Arduino

### Another ENC28J60 library?

This is the definitive library for using ENC28J60 hardware in Arduino platform!

I have been developing this library for 2 years now. Just yesterday I managed to implement the last functionality: DMA copy for TX buffer, avoiding and saving Arduino's RAM!

EtherEncLib is the only library for ENC28J60 that relays all its power from its internal buffer: 8K Dual Port RAM!

![ENC28J60's 8K Dual Port RAM](http://www.seriallink.com.br/lab/Arduino/enc28j60_5.jpg)

For all other libraries ENC28J60 8k Dual Port RAM feature is only used as Transmit/Receive (RXTX) buffer. Ok, 8K for TCP packet buffer?

That is not a limitation for EtherEncLib! 