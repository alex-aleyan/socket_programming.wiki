This chapter dives into:
  * Socket **__Domain__** Argument (**AF_UNIX/AF_LOCAL**, or **PF_INET/AF_INET** macro).
  * Socket **__Type__** Argument.
  * Socket **__Protocol__** Argument (IPPROTO_UDP)

### Using socket() Functions:
  * Recall **socketpair()** function can be used locally only thus the Domain can only take on AF_LOCAL value only.
  * The **int socket(int domain, int type, int protocol)** function allows creating a socket of any supported protocol family.
  * The **int socket(int domain, int type, int protocol)** function accepts these 3 arguments:
    * The socket **Domain** (specifies protocol family to use: **LOCAL** or **INET**).
    * The socket **Type** (specifies socket type to use: **DGRAM** or **STREAM**)
    * The socket **Protocol** (specifies socket protocol to use: **TCP** or **UDP**)
  * The **int socket(int domain, int type, int protocol)** function **return value** is the **socket**, and -1 is returned if error occurred (see errno).
    
    ```
    #include <sys/types.h>
    #include <sys/socket.h>
    int socket(int domain, int type, int protocol);
    ```
    

### Socket Domain (a.k.a Address Family):
  * Domain argument specifies the **Protocol Family** (not specific protocol).
  * Domain is specified as eitther the **PF_INET** or **AF_INET**.
  * The **PF_INET** macro is advised to be used in preference over the **AF_INET** macro to specify the domain.
  * Socket Domain values:
    * **AF_UNIX/AF_LOCAL** specifies a local socket.
    * **PF_INET/AF_INET** specifies a network socket.
    * **AF_X25**
    * **APPLETALK**
  * When creating a socket using **socketpair()** or **socket()** function, specify the **Socket Domain** using **PF_LOCAL** value. When specifying the **Address Family** for the created socket, use **AF_LOCAL** value:
    
    ```
    int z; /* Status Code */
    int sp[2]; /* Socket Pair */
    struct sockaddr_un adr_unix; /* AF_LOCAL */
    
    z = socketpair(PF_LOCAL,SOCK_STREAM,0,sp);
    …
    adr_unix.sun_family = AF_LOCAL;
    ```
    

### Socket Type (/usr/include/bits/socket.h ):
  * ```/usr/include/bits/socket.h```
  * Specifies how a socket will interface with your program and determines the protocol available.
  * The socket Type can take on these values (1st two are the most used):
    * **SOCK_STREAM** (popular): used to perform stream IO with a remote socket.
    * **SOCK_DGRAM** (popular; aka **UDP** User Datagram Protocl): 
    * **SOCK_SEQPACKET**: typically used on non-internet protocols as X.23 or amateur radio protocol AX.25.
    * **SOCK_RAW**: specifies a "raw" interface to the socket which allows more direct control over communication and packets (allows each field to be specified manually including MAC addresses?)
  * **SOCK_STREAM**:
    * Bytes received at the other end as one continuous stream of bytes:
      * without **dividing lines** or **boundaries**. 
      * no **ecord length**, **lock size**, or **concept of a packet** at the receiving end.
      * this means that 2 writes of 20 and 30 bytes may produce a single read of 50 bytes on the receiving end as one combined unit of 50 bytes.
    * The **order** of the transmitted bytes is preserved!
    * Data is guaranteed to arrive without **error** and error correction is implemented.
    * The data is transported over a **pair of connected sockets**.
    * the **SOCK_STREAM** type requires connection to be established before communications can be performed.
  * **SOCK_DGRAM**:
    * Data is not required to arrive in sequence thus packets may arrive out of order.
    * Packets maybe lost without any knowledge of the loss and no error recovery is implemented.
    * Datagram packets have practical **size limits**. Exceeding these limits will make them undeliverable through certain routers and nodes.
    * **SOCK_DGRAM** does not imply a connection meaning packets can be destined to different recipient!
  * **SOCK_SEQPACKET**:
    * Similar to **SOCK_STREAM** but **SOCK_SEQPACKET** preserves the **message boundaries**.
    * The **order** of transmitted data is guaranteed to be **preserved**.
    * The data written is guaranteed to be delivered **without errors**.
    * The data is transported over a pair of **connected sockets**.
    * The **SOCK_SEQPACKET** is **__NOT__** supported for **PF_INET**.
    * The **SOCK_SEQPACKET** is supported for **PF_X25**.

### Socket Protocol (/usr/include/netinet/in.h):
  * ''/usr/include/netinet/in.h''
  * The protocol parameter of the **socket(2)** or **socketpair(2)** function configures the protocol used.
  * When the protocol argument is specified as zero, it's up to kernel to choose the correct protocol according to the provided **Socket Domain** and **Socket Type** parameters.
  * See **protocols(5)** or ''</usr/include/netinet/in.h>'' for macros to be used to specify the **Socket Protocol**.
  * Using **AF_LOCAL** and **SOCK_STREAM**:
    * **zero** is the only support **Socket Protocol** value.
    * Used to allow one process to communicate with another process within the same **Host**.
    
    ```
    int sockNum;
    sockNum = socket(PF_LOCAL,SOCK_STREAM,0); // where sockNum received the socket number
    if ( sockNum == −1 ) perror("socket()");
    ```
    
  * Using **PF_LOCAL** and **SOCK_DGRAM**:
    * the **SOCK_DGRAM** socket type is used when the message boundaries need to be preserved.
    * The **SOCK_DGRAM** socket type is reliable (rarely **KERNEL Buffer Shortages** may cause **PF_LOCAL** packets to be lost)
    * no specific protocol type is permitted for **PF_LOCAL** domain sockets.
        
        ```
        int sockNum;
        sockNum = socket(PF_LOCAL,SOCK_DGRAM,0); // where sockNum received the socket number
        if ( sockNum == −1 ) perror("socket()");
        ```
        
  * Using **PF_INET** and **SOCK_STREAM (TCP Protocol by default)**:
    * If **Socket Protocol** is specified as **zero**, the **IPPROTO_TCP** (TCP/IP transport layer; sequencing, error control and recovery) is used by default.
    * The **IPPROTO_TCP** is defined in ''/usr/include/netinet/in.h'' 
        
        ```
        int sockNum;
        sockNum = socket(PF_INET,SOCK_STREAM,0); // where sockNum received the socket number
        if ( sockNum == −1 ) perror("socket()");
        ```
        
  * Using **PF_INET** and **SOCK_DGRAM (UDP Protocol by default)**:
    * **PF_INET** and **SOCK_DGRAM** causes the KERNEL to choose the **UDP Protocol**.
    * A **datagram** is a standolone packet information.
    * The **UDP Protocol** allows the application to send datagrams from your socket to the remote socket.
    * Not a reliable service.
    * Using **zero** or **IPPROTO_UDP** as a **Protocol Argument** configure the socket as a UDP socket.
    
    ```
    int sockNum1,sockNum2;
    sockNum1 = socket(PF_INET,SOCK_DGRAM, 0); // where sockNum received the socket number 
    sockNum2 = socket(PF_INET,SOCK_DGRAM, IPPROTO_UDP); // where sockNum received the socket number 
    if ( sockNum == −1 ) perror("socket()");
    ```
    
  * The 3 most common Socket Arguments:
    
    | The 3 most common Socket Arguments  |                 |                      |                           |
    | ----------------------------------- | --------------- | -------------------- | ------------------------- |
    | Domain (1)                          | Socket Type (2) | Protocol (3)         | Description               |
    | **PF_LOCAL**                        | **SOCK_STREAM** | 0                    | Local Stream Socket       |
    | **PF_LOCAL**                        | **SOCK_DGRAM**  | 0                    | Local Datagram Socket     |
    | **PF_INET**                         | **SOCK_STREAM** | 0 (**IPPROTO_TCP**)  | **TCP/IP** Stream Socket  |
    | **PF_INET**                         | **SOCK_DGRAM**  | 0 (**IPPROTO_UDP**)  | **UDP** Datagram Socket   |
    

    
    | Local and Internet Socket Protocols Summary |              |             |
    | ------------------------------------------- | ------------ | ----------- |
    | Domain                                      | Socket Type  | Description |
    | PF_LOCAL                                    |SOCK_STREAM   |Provides a stream-oriented socket within the local host. This is a connection-oriented service—reliable and sequenced. Note that PF_UNIX is equivalent to PF_LOCAL.|
    | PF_LOCAL                                    |SOCK_DGRAM    |Provides datagram services within the local host. Note that this service is connectionless, but reliable, with the possible exception that packets might be lost if kernel buffers should become exhausted.|
    | PF_INET                                     |SOCK_STREAM   |Stream I/O services for Internet connected sockets. Implies the TCP/IP protocol—reliable and sequenced.|
    | PF_INET                                     |SOCK_DGRAM    |Datagram I/O services for Internet connectionless sockets. This combination implies UDP (User Datagram Protocol). This service is unreliable.|
    | PF_INET6                                    |SOCK_STREAM   |Stream I/O services for Internet IPv6 connected sockets. Implies the TCP/IP protocol, reliable, and sequenced.|
    | PF_INET6                                    |SOCK_SEQPACKET|Stream I/O services for Internet IPv6 connected sockets. Implies the use of the TCP/IP protocol. This service is reliable, message boundaries are preserved, and sequence of data is preserved.|
    | PF_INET6                                    |SOCK_DGRAM    |Datagram I/O services for Internet IPv6 connectionless sockets. This combination implies UDP (User Datagram Protocol). This service is unreliable.|
    