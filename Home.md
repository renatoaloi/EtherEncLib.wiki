#Welcome to the EtherEncLib wiki!
## ENC28J60 Library for Arduino

### Story Behind The Show
The truth is ENC28J60 was not made/meant to run under an Arduino! The math is very simple: Arduino UNO is based on ATMega328p, and it has only 2Kbytes for RAM space. There is not enough! Simple as that!

There are sucessfull library implementations about that hardware, but all of them are based on Pascal Stang code. That particular code has a huge limitation that is send just one packet as response to client request.

Recently, EtherCard (another library, but a good one!), had a contribution from a Member that now it affords sending more than one packet! 

Problem solved? No! The real issue here is that we are (at all versions) limited by a char buffer with 700 or 900 bytes! That is not enough!

So I have decided to build the EtherEncLib. And I was not satisfied with Pascal Stang approach!

I took another way, then. Searching for ENC28J60 code from Microchip site, I got my eyes on that code made originally by Howard Schlunder, when working at Microchip's office!

There is one little difference between Howard and Pascal codes. The first one has a guideline for using ENC28J60 8K eeprom buffer! Yes! 8k!!! So I took it! All of it! Of course did not fit in the ATMega's little RAM. I went hours, days, months shaving the code...

So we have got to the end of first (master branch) version ...

### What is the enc28coremerge branch?
Ok, starting the point we left at master branch story, I was not still using ENC28J60 hardware buffer!
So, based on other project of mine, I wrote the necessary modifications to ripout every middleware buffer we got at first version.

Ok! I have done it! Now I am using full 8k Buffer from ENC28J60 hardware.

Arduino's RAM Consumption: 182 bytes (from 3 buffers)
