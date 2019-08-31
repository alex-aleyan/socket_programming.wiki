|  Layer:             |  Field                                                              |           |
| ------------------- | ------------------------------------------------------------------- | --------- |
|  Link Layer         |  **Destination MAC<47:40>                                       **  |  byte 0   |
|  Link Layer         |  **Destination MAC<31:24>                                       **  |  byte 1   |
|  Link Layer         |  **Destination MAC<23:16>                                       **  |  byte 2   |
|  Link Layer         |  **Destination MAC<15:8>                                        **  |  byte 3   |
|  Link Layer         |  **Destination MAC<7:0>                                         **  |  byte 4   |
|  Link Layer         |  **Source MAC<47:40>                                            **  |  byte 5   |
|  Link Layer         |  **Source MAC<39:32>                                            **  |  byte 6   |
|  Link Layer         |  **Source MAC<31:24>                                            **  |  byte 7   |
|  Link Layer         |  **Source MAC<23:16>                                            **  |  byte 8   |
|  Link Layer         |  **Source MAC<15:8>                                             **  |  byte 9   |
|  Link Layer         |  **Source MAC<7:0>                                              **  |  byte 10  |
|  Link Layer         |  **Ether Type<15:8>                                             **  |  byte 11  |
|  Link Layer         |  **Ether Type<7:0>                                              **  |  byte 11  |
|  IP Layer           |  **IP Version<3:0> & IHL<3:0>                                   **  |  byte 12  |
|  IP Layer           |  **TOS/DSCP<5:0> & ECN<1:0>                                     **  |  byte 13  |
|  IP Layer           |  **Total Packet Length<15:8>                                    **  |  byte 14  |
|  IP Layer           |  **Total Packet Length<7:0>	                                    **  |  byte 15  |
|  IP Layer           |  **Message ID<15:8>							                    **  |  byte 16  |
|  IP Layer           |  **Message ID<7:0>							                    **  |  byte 17  |
|  IP Layer           |  **Flags<2:0> & Fragment Offset<12:8>	                        **  |  byte 18  |
|  IP Layer           |  **Fragment Offset<7:0>							                **  |  byte 19  |
|  IP Layer           |  **TTL<7:0>							                            **  |  byte 20  |
|  IP Layer           |  **Protocol<7:0>							                    **  |  byte 21  |
|  IP Layer           |  **Header Checksum<15:0>							            **  |  byte 22  |
|  IP Layer           |  **Header Checksum<7:0>							                **  |  byte 23  |
|  IP Layer           |  **Source IP<31:24>							                    **  |  byte 24  |
|  IP Layer           |  **Source IP<23:16>							                    **  |  byte 25  |
|  IP Layer           |  **Source IP<15:8>							                    **  |  byte 26  |
|  IP Layer           |  **Source IP<7:0>							                    **  |  byte 27  |
|  IP Layer           |  **Destination IP<31:24>							            **  |  byte 28  |
|  IP Layer           |  **Destination IP<23:16>							            **  |  byte 29  |
|  IP Layer           |  **Destination IP<15:8>							                **  |  byte 30  |
|  IP Layer           |  **Destination IP<7:0>							                **  |  byte 31  |
|  Transport Layer    |  **Source IP<15:8>							                    **  |  byte 32  |
|  Transport Layer    |  **Source IP<7:0>							                    **  |  byte 33  |
|  Transport Layer    |  **Destination IP<31:24>					                    **  |  byte 34  |
|  Transport Layer    |  **Destination IP<23:16>					                    **  |  byte 35  |
|  Transport Layer    |  **Destination IP<15:8>						                    **  |  byte 36  |
|  Transport Layer    |  **Destination IP<7:0>						                    **  |  byte 37  |
|  Application Layer  |  **version<7:6> & padding<5> & extension<4> & CSRC_Count<3:0>   **  |  byte 38  |
|  Application Layer  |  **Marker<7> & Payload Type<6:0>						        **  |  byte 39  |
|  Application Layer  |  **Sequence Number<15:0>							            **  |  byte 40  |
|  Application Layer  |  **Sequence Number<7:0>							                **  |  byte 41  |
|  Application Layer  |  **Timestamp<31:24>							                    **  |  byte 42  |
|  Application Layer  |  **Timestamp<23:16>							                    **  |  byte 43  |
|  Application Layer  |  **Timestamp<15:8>							                    **  |  byte 44  |
|  Application Layer  |  **Timestamp<7:0>							                    **  |  byte 45  |
|  Application Layer  |  **SSRC ID<31:24>							                    **  |  byte 46  |
|  Application Layer  |  **SSRC ID<23:16>							                    **  |  byte 47  |
|  Application Layer  |  **SSRC ID<15:8>							                    **  |  byte 48  |
|  Application Layer  |  **SSRC ID<7:0>							                        **  |  byte 48  |
|  Application Layer  |  **Extension Header ID<15:8>							        **  |  byte 49  |
|  Application Layer  |  **Extension Header ID<7:0>							            **  |  byte 50  |
|  Application Layer  |  **Extension Header Length<15:8>							    **  |  byte 51  |
|  Application Layer  |  **Extension Header Length<7:0>							        **  |  byte 52  |
|  Application Layer  |  **Packet Number<15:8>							                **  |  byte 53  |
|  Application Layer  |  **Packet Number<7:0>							                **  |  byte 54  |
|  Application Layer  |  **Total Packets<15:8>							                **  |  byte 55  |
|  Application Layer  |  **Total Packets<7:0>							                **  |  byte 56  |

| Layer:                    |  byte 3                       |  byte 2                               |  byte 1                           |  byte 0                                                       |              |
| ------------------------- | ----------------------------- | ------------------------------------- | --------------------------------- | ------------------------------------------------------------- | ------------ |
|  Link Layer               |  Destination MAC<39:32>       |  Destination MAC<47:40>               |  pad                              |  pad                                                          | 32-bit Reg0  |
|  Link Layer               |  Destination MAC<7:0>         |  Destination MAC<15:8>                |  Destination MAC<23:16>           |  Destination MAC<31:24>                                       | 32-bit Reg1  |
|  Link Layer               |  Source MAC<23:16>            |  Source MAC<31:24>                    |  Source MAC<39:32>                |  Source MAC<47:40>                                            | 32-bit Reg2  |
|  Link Layer               |  Ether Type<7:0>              |  Ether Type<15:8>                     |  Source MAC<7:0                   |  Source MAC<15:8>                                             | 32-bit Reg3  |
|  IP Layer (IPv4)          |  Total Packet Length<7:0>     |  Total Packet Length<15:8>            |  TOS/DSCP<5:0> & ECN<1:0>         |  IP Version<3:0> & IHL<3:0>                                   | 32-bit Reg4  |
|  IP Layer (IPv4)          |  Fragment Offset<7:0>         |  Flags<2:0> & Fragment Offset<12:8>   |  Message ID<7:0>                  |  Message ID<15:8>                                             | 32-bit Reg5  |
|  IP Layer (IPv4)          |  Header Checksum<7:0>         |  Header Checksum<15:0>                |  Protocol<7:0>                    |  TTL<7:0>                                                     | 32-bit Reg6  |
|  IP Layer (IPv4)          |  Source IP<7:0>               |  Source IP<15:8>                      |  Source IP<23:16>                 |  Source IP<31:24>                                             | 32-bit Reg7  |
|  IP Layer (IPv4)          |  Destination IP<7:0>          |  Destination IP<15:8>                 |  Destination IP<23:16>            |  Destination IP<31:24>                                        | 32-bit Reg8  |
|  Transport Layer (UDP)    |  Destination Port<7:0>        |  Destination Port<15:8>               |  Source Port<7:0>                 |  Source Port<15:8>                                            | 32-bit Reg9  |
|  Transport Layer (UDP)    |  Checksum<7:0>                |  Checksum<15:8>                       |  UDP Length<7:0>                  |  UDP Length<15:8>                                             | 32-bit Reg10 |
|  Application Layer(RTP)   |  Sequence Number<7:0>         |  Sequence Number<15:0>                |  Marker<7> & Payload Type<6:0>    |  version<7:6> & padding<5> & extension<4> & CSRC_Count<3:0>   | 32-bit Reg11 |
|  Application Layer(RTP)   |  Timestamp<7:0>               |  Timestamp<15:8>                      |  Timestamp<23:16>                 |  Timestamp<31:24>                                             | 32-bit Reg12 |
|  Application Layer(RTP)   |  SSRC ID<7:0>                 |  SSRC ID<15:8>                        |  SSRC ID<23:16>                   |  SSRC ID<31:24>                                               | 32-bit Reg13 |
|  Application Layer(RTP)   |  Extension Header Length<7:0> |  Extension Header Length<15:8>        |  Extension Header ID<7:0>         |  Extension Header ID<15:8>                                    | 32-bit Reg14 |
|  Application Layer(RTP)   |  Total Packets<7:0>           |  Total Packets<15:8>	                |  Packet Number<7:0>               |  Packet Number<15:8>                                          | 32-bit Reg15 |

