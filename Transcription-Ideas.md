## Ideas to be heavily considered
- use as much information as you can!
  - distinguish direction (e.g. half of the chars for A->B and the other half for B->A)
- find out what features we can use (that are non-encrypted)
- we can use:
  - IP packet length
  - IP packet header information
- use **BINNING**!
  - if I use IP packet length, do not use the same bins!
  - it is not efficient to do that!
  - probably 99% of packets are smaller than 10k bytes (maybe even less)
  - therefore use most of the characters for binning first 10k bytes and few remaining characters for binning > 10k bytes

## Security Protocols
- we care only about TCP/IP communication

### IPSec
- https://en.wikipedia.org/wiki/IPsec
- authenticates and encrypts the packets of data to provide secure encrypted communication between two computers over an Internet Protocol network
- it is used in virtual private networks (VPNs).

![IPSec encryption schema](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.softwaretestinghelp.com%2Fipsec-protocol%2F&psig=AOvVaw2T_tqjlhZf2VbJHSJxgPWQ&ust=1613851764505000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCLC16Lvg9u4CFQAAAAAdAAAAABAh)