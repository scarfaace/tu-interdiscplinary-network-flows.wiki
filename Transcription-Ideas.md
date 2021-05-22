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

---

## Flows Definition Distinction

[[source]](https://ieeexplore.ieee.org/document/9260017#:~:text=Cross-Layer%20Profiling%20of%20Encrypted%20Network%20Data%20for%20Anomaly%20Detection,-Abstract:%20In%20January&text=The%20cross-layer%20multi-key,for%20other%20types%20of%20attacks.)

### 5-tuple
- 5 attributes - “sourceIPAddress”, “destinationIPAddress”, “sourceTransportPort”, “destinationTransportPort”, “protocol-Identifier” 
- such 5-tuple datasamples (entries) capture information about the _application_

### 2-tuple
- 2 attributes - “sourceIPAddress”, “destinationIPAddress”
- such 2-tuple datasamples profile _conversations_ between hosts (**this is our case - what we want!**)

### 1-tuple
- 1 attribute - either “sourceIPAddress” or “destinationIPAddress”
- such 1-tuple datasamples profile endpoint behaviors

---

## Security Protocols
- we care only about TCP/IP communication

### IPSec
- https://en.wikipedia.org/wiki/IPsec
- authenticates and encrypts the packets of data to provide secure encrypted communication between two computers over an Internet Protocol network
- it is used in virtual private networks (VPNs).
- the following image shows us that the following elements get encrypted:
  - IP header
  - other headers (e.g. TCP header)
  - payloads
- ![IPSec encryption schema](https://github.com/scarfaace/tu-interdiscplinary-network-flows/blob/main/wiki/img/ipsec.png)
- it means that we can not extract anything non-encrypted from the IP packet (IP header as well as the whole IP payload)

### SSL vs IPSec
- the following picture taken from [this page](http://www.iwar.org.uk/comsec/resources/standards/germany/itbpm/s/s4090.htm) shows that:
  - IPSec encrypts everything from Switching Layer upwards (the whole IP packet, therefore we can not get protocol identifier (TCP/UDP,...))
  - SSL encrypts everything from Transport Layer upwards (protocol identifier is available)
- ![http://www.iwar.org.uk/comsec/resources/standards/germany/itbpm/s/s4090.htm](https://github.com/scarfaace/tu-interdiscplinary-network-flows/blob/main/wiki/img/ISO-OSI_SSL-IPSec.gif)

### List of IP Protocol Numbers
https://en.wikipedia.org/wiki/List_of_IP_protocol_numbers