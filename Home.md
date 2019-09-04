This wiki is my cheatsheet for "Linux Socket Programming by Example" by Warren W. Gay. This wiki is meant to be used as a reference only to be used after you worked thru the book, and not a stand alone study reference. To actually learn the subject, purchase the book and work thru it.

:blue_book: ["Linux Socket Programming by Example" by Warren W. Gay](https://smile.amazon.com/Linux-Socket-Programming-Example-Warren/dp/0789722410/ref=sr_1_3?keywords=socket+programming+by+example&qid=1567607188&s=gateway&sr=8-3) :blue_book:

###  Transmit Byte Order:

| Layer:            |  Field                                                            |           |
| ----------------- | ----------------------------------------------------------------- | --------- |
| Link Layer        | **Destination MAC<47:40>                                       ** |  byte 0   |
| Link Layer        | **Destination MAC<31:24>                                       ** |  byte 1   |
| Link Layer        | **Destination MAC<23:16>                                       ** |  byte 2   |
| Link Layer        | **Destination MAC<15:8>                                        ** |  byte 3   |
| Link Layer        | **Destination MAC<7:0>                                         ** |  byte 4   |
| Link Layer        | **Source MAC<47:40>                                            ** |  byte 5   |
| Link Layer        | **Source MAC<39:32>                                            ** |  byte 6   |
| Link Layer        | **Source MAC<31:24>                                            ** |  byte 7   |
| Link Layer        | **Source MAC<23:16>                                            ** |  byte 8   |
| Link Layer        | **Source MAC<15:8>                                             ** |  byte 9   |
| Link Layer        | **Source MAC<7:0>                                              ** |  byte 10  |
| Link Layer        | **Ether Type<15:8>                                             ** |  byte 11  |
| Link Layer        | **Ether Type<7:0>                                              ** |  byte 11  |
| Network Layer     | **IP Version<3:0> & IHL<3:0>                                   ** |  byte 12  |
| Network Layer     | **TOS/DSCP<5:0> & ECN<1:0>                                     ** |  byte 13  |
| Network Layer     | **Total Packet Length<15:8>                                    ** |  byte 14  |
| Network Layer     | **Total Packet Length<7:0>	                                   ** |  byte 15  |
| Network Layer     | **Message ID<15:8>                                             ** |  byte 16  |
| Network Layer     | **Message ID<7:0>                                              ** |  byte 17  |
| Network Layer     | **Flags<2:0> & Fragment Offset<12:8>                           ** |  byte 18  |
| Network Layer     | **Fragment Offset<7:0>                                         ** |  byte 19  |
| Network Layer     | **TTL<7:0>                                                     ** |  byte 20  |
| Network Layer     | **Protocol<7:0>                                                ** |  byte 21  |
| Network Layer     | **Header Checksum<15:0>                                        ** |  byte 22  |
| Network Layer     | **Header Checksum<7:0>                                         ** |  byte 23  |
| Network Layer     | **Source IP<31:24>                                             ** |  byte 24  |
| Network Layer     | **Source IP<23:16>                                             ** |  byte 25  |
| Network Layer     | **Source IP<15:8>                                              ** |  byte 26  |
| Network Layer     | **Source IP<7:0>                                               ** |  byte 27  |
| Network Layer     | **Destination IP<31:24>                                        ** |  byte 28  |
| Network Layer     | **Destination IP<23:16>                                        ** |  byte 29  |
| Network Layer     | **Destination IP<15:8>                                         ** |  byte 30  |
| Network Layer     | **Destination IP<7:0>                                          ** |  byte 31  |
| Transport Layer   | **Source IP<15:8>                                              ** |  byte 32  |
| Transport Layer   | **Source IP<7:0>                                               ** |  byte 33  |
| Transport Layer   | **Destination IP<31:24>                                        ** |  byte 34  |
| Transport Layer   | **Destination IP<23:16>                                        ** |  byte 35  |
| Transport Layer   | **Destination IP<15:8>                                         ** |  byte 36  |
| Transport Layer   | **Destination IP<7:0>                                          ** |  byte 37  |
| Application Layer | **version<7:6> & padding<5> & extension<4> & CSRC_Count<3:0>   ** |  byte 38  |
| Application Layer | **Marker<7> & Payload Type<6:0>                                ** |  byte 39  |
| Application Layer | **Sequence Number<15:0>                                        ** |  byte 40  |
| Application Layer | **Sequence Number<7:0>                                         ** |  byte 41  |
| Application Layer | **Timestamp<31:24>                                             ** |  byte 42  |
| Application Layer | **Timestamp<23:16>                                             ** |  byte 43  |
| Application Layer | **Timestamp<15:8>                                              ** |  byte 44  |
| Application Layer | **Timestamp<7:0>                                               ** |  byte 45  |
| Application Layer | **SSRC ID<31:24>                                               ** |  byte 46  |
| Application Layer | **SSRC ID<23:16>                                               ** |  byte 47  |
| Application Layer | **SSRC ID<15:8>                                                ** |  byte 48  |
| Application Layer | **SSRC ID<7:0>                                                 ** |  byte 48  |
| Application Layer | **Extension Header ID<15:8>                                    ** |  byte 49  |
| Application Layer | **Extension Header ID<7:0>                                     ** |  byte 50  |
| Application Layer | **Extension Header Length<15:8>                                ** |  byte 51  |
| Application Layer | **Extension Header Length<7:0>                                 ** |  byte 52  |
| Application Layer | **Packet Number<15:8>                                          ** |  byte 53  |
| Application Layer | **Packet Number<7:0>                                           ** |  byte 54  |
| Application Layer | **Total Packets<15:8>                                          ** |  byte 55  |
| Application Layer | **Total Packets<7:0>                                           ** |  byte 56  |

### Example of Little Endian 32-bit Machine:

| Layer:                    | byte 3                   | byte 2                             | byte 1                   | byte 0                     | Regs: |
| :------------------------ | :----------------------: | :--------------------------------: | :----------------------: | :------------------------: | ----- |
| L2 (MAC): Data_Link_Layer | Dest_MAC<39:32>          | Dest_MAC<47:40>                    | pad                      | pad                        | Reg0  |
| L2 (MAC): Data_Link_Layer | Dest_MAC<7:0>            | Dest_MAC<15:8>                     | Dest_MAC<23:16>          | Dest_MAC<31:24>            | Reg1  |
| L2 (MAC): Data_Link_Layer | Src_MAC<23:16>           | Src_MAC<31:24>                     | Src_MAC<39:32>           | Src_MAC<47:40>             | Reg2  |
| L2 (MAC): Data_Link_Layer | Ether_Type<7:0>          | Ether_Type<15:8>                   | Src_MAC<7:0              | Src_MAC<15:8>              | Reg3  |
| L3 (IP): Network_Layer    | Total_Packet_Length<7:0> | Total_Packet_Length<15:8>          | TOS/DSCP<5:0> & ECN<1:0> | IP_Version<3:0> & IHL<3:0> | Reg4  |
| L3 (IP): Network_Layer    | Fragment_Offset<7:0>     | Flags<2:0> & Fragment Offset<12:8> | Message ID<7:0>          | Message_ID<15:8>           | Reg5  |
| L3 (IP): Network_Layer    | Header_Checksum<7:0>     | Header_Checksum<15:0>              | Protocol<7:0>            | TTL<7:0>                   | Reg6  |
| L3 (IP): Network_Layer    | Src_IP<7:0>              | Src_IP<15:8>                       | Src_IP<23:16>            | Src_IP<31:24>              | Reg7  |
| L3 (IP): Network_Layer    | Dest_IP<7:0>             | Dest_IP<15:8>                      | Dest_IP<23:16>           | Dest_IP<31:24>             | Reg8  |
| L4 (UDP): Transport_Layer | Dest_Port<7:0>           | Dest_Port<15:8>                    | Src_Port<7:0>            | Src_Port<15:8>             | Reg9  |
| L4 (UDP): Transport_Layer | Checksum<7:0>            | Checksum<15:8>                     | UDP_Length<7:0>          | UDP_Length<15:8>           | Reg10 |
