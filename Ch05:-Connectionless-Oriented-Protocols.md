The two basic modes of communication via sockets:
  * Connectionless-Oriented Protocols (**UDP**): requires no connection to be established to communicate
  * Connection-Oriented Protocols (**TCP**): requires a number of packets to be exchanged between the two endpoint before any data can be exchanged.

### Connectionless-Oriented Protocols (UDP:User Datagram Protocol):
  * Requires no connection to be established to communicate.
  * Once Connectionless Socket is created, you can send a message to any socket willing to receive it!
  * Since no connection is established between the sockets which allows each message to be sent to a different socket.

### Advantages of Connectionless-Oriented Protocols (UDP):
  * Simple
  * Flexible (can send messages to different recipients).
  * Efficient & Fast (since no connection is required, the number of message packets is reduced).
  * Broadcast Capability (multicast).

### Disadvantages of Connectionless-Oriented Protocols (UDP):
  * unreliable: the Connectionless-Oriented Protocols (UDP) is not reliable (quietly discarded on the network due to checksum errors).
  * no sequncing: No sequencing of multiple datagrams (cannot reconstruct the message from out of order messages)
  * Message size limitations: 6550 = 0xffff - (sizeof(IP Header) + sizeof(UDP Header)) = 65535-(20+8) = 65507
  * Other Problems:
    * Receiving Host or Router is unable to allocate enough buffer space to hold the UDP packet.
    * Out of sequence arrival due to different routing of 2 or more messages.
    * The theoretical Maximum Size of a UDP Datagram is 64KB where UNIX hosts support maximum 32KB (can be as low as 8KB). If the large UDP packet is broken up into several smaller IP Fragments, reassembly requires buffers to be allocated to hold the IP Fragments. Competition for buffers may cause the reassembly to be abandoned and UDP packet is quietly dropped as a result.

### Sending UDP DGRAMS:
* The function used for sending a datagram must allow you to specify the address of the intended recipient.
* The sendto() function allows to write a datagram and to specify the destination address of the receiver.
    
    ```
    #include <sys/types.h>
    #include <sys/socket.h>

    //int sendto(int txSockNum, const void *txMsgBuf, int txMsgBufLen, unsigned flags, const struct sockaddr *rxAddr, int rxAddrLen);
    ```
    
* **txSockNum**: the socket number returned by ''socket()'' function.
* **txMsgBuf**: the pointer to the buffer containing the datagram message.
* **txMsgBufLen**: the length of the message contained in **msgBuf** (use ''strlen(msgBuf)+1;'' +1 since terminator is added)
* **flags** leave blank (see /include/linux/socket.h):
    
    | Flag          | Hexadecimal | Meaning                                                    |
    | ------------- | ----------- | ---------------------------------------------------------- |
    | 0             | 0x0000      |Normal—no special options                                   |
    | MSG_OOB       | 0x0001      | Processes out-of-band data                                 |
    | MSG_DONTROUTE | 0x0004      | Bypasses routing; uses direct interface                    |
    | MSG_DONTWAIT  | 0x0040      | Does not block; waiting to write                           |
    | MSG_NOSIGNAL  | 0x4000      | Does not raise SIGPIPE when the other end has disconnected |

* **rxAddr** a pointer to ''struct sockaddr_in rxAddress'';
* **rxAddrLen** size of **to** address
* **int return**: is the number of bytes sent!;

* **Minimum Code Required for Transmitter (with CL support):**
    
    ```
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <errno.h>
    #include <string.h>
    #include <time.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    #include <sys/types.h>
    #include <sys/socket.h>
    
    
    int main (int argc, char **argv)
    {
    struct sockaddr_in rxAddress;
    memset(&rxAddress, 0, sizeof(rxAddress));
    rxAddress.sin_family = AF_INET; // Receiving Socket Family
    rxAddress.sin_port = htons(9090); // Receiving Socket Port Number
    rxAddress.sin_addr.s_addr = inet_addr("192.168.43.151"); // Receiving Socket IP Address
    
    int txSocket;
    txSocket = socket(AF_INET,SOCK_DGRAM,0);
    
    int testToBail = -1; 
    char txDgramBuffer[512]="Hello World\n"; // allocate software buffer
    if ( argc >= 2) 
    {
      strncpy(txDgramBuffer, strcat(argv[1], "\0"), strlen(argv[1])+1 );
      printf("i\nstrlen(&argv[1]): %d\n", strlen(argv[1]));
      printf("\ntxDgramBuffer: %s\n", txDgramBuffer);
      testToBail=sendto(txSocket,argv[1],strlen(txDgramBuffer),0,(struct sockaddr *) &rxAddress, sizeof(rxAddress) );
      if ( testToBail < 0) printf("Failed to send\n");
    }
    else
    {
      testToBail=sendto(txSocket,txDgramBuffer,strlen(txDgramBuffer),0,(struct sockaddr *) &rxAddress, sizeof(rxAddress) );
      if ( testToBail < 0) printf("Failed to send\n");
    }
    
    return 0;
    }
    
    ```
    

### Receive UDP DGRAMS:
* Allows to receive the Transmitter's Address as you receive the datagram!
    
    ```
    #include <sys/types.h>
    #include <sys/socket.h>
    
    int recvfrom(int rxSockNum, void *rxMsgBuf, int rxMsgBufLen, unsigned flags, struct sockaddr *txSockAddr,int *txSockAddrLen);
    ```
    
* **rxSockNum**: Receiving Socket Number returned by the socket() function.
* **rxMsgBuf**: the pointer to the receive buffer that's receiving the datagram message.
* **rxMsgBufLen**: the maximum length of the receive buffer.
* **flags**:

| Flag          | Hexadecimal | Meaning                                                                                            |
| ------------- | ----------- | -------------------------------------------------------------------------------------------------- |
| 0             | 0x0000      | Normal—no special options                                                                          |
| MSG_OOB       | 0x0001      | Processes out-of-band data                                                                         |
| MSG_PEEK      | 0x0002      | Reads a datagram without actually removing it from the kernel's receive queue.                     |
| MSG_WAITALL   | 0x0100      | Requests that the operation block until the full request has been satisfied (with some exceptions) |
| MSG_ERRQUEUEL | 0x2000      | Receives a packet from the error queue                                                             |
| MSG_NOSIGNAL  | 0x4000      | Turns off the raising of SIGPIPE for stream sockets when the other end has become disconnected     |

* **txSockAddr**: the pointer to the receiving socket address buffer which will receive the sender's address.
* **txSockAddrLen**: the pointer to the maximum lendth in bytes of the receive socket address buffer; upon return from the function, the actual size of the address received is placed into this variable! Thus it acts as an input upon call and output once the recvfrom() function is executed!
* **int return**:
    * **-1** if error occured, consult **errno**
    * **Otherwise**, the return value is the number of bytes received.

        ```
        #include <sys/types.h>
        #include <sys/socket.h>
        
        int recvfrom(int rxSockNum, void *rxMsgBuf, int rxMsgBufLen, unsigned flags, struct sockaddr *txSockAddr,int *txSockAddrLen);
        ```

  * **Minimum Code Required for Receiver:**
      
      ```
        #include <stdio.h>
        #include <unistd.h>
        #include <stdlib.h>
        #include <errno.h>
        #include <string.h>
        #include <time.h>
        #include <sys/types.h>
        #include <sys/socket.h>
        #include <netinet/in.h>
        #include <arpa/inet.h>
        
        
        static void bail(const char *on_what)
        {
          fputs(strerror(errno), stderr);
          fputs(": ",stderr);
          fputs(on_what,stderr);
          fputc('\n',stderr);
          exit(1);
        }
        
        
        int main(int argc, char **argv)
        {
          int testToBail;
          struct sockaddr_in rxAddress; // AF_INET
          struct sockaddr_in txAddress; // AF_INET
          int rxSocket;
          char receiveDgramBuffer[512];	// Receive Buffer
          
          rxSocket = socket(AF_INET,SOCK_DGRAM,0);
          if (rxSocket == -1) bail("Failed to create a socket; see line: rxSocket=socket(AF_INET,SOCKET_DGRAM,0);");
          
          memset(&rxAddress, 0, sizeof(rxAddress));
          rxAddress.sin_family = AF_INET;
          rxAddress.sin_port = htons(9090);
          rxAddress.sin_addr.s_addr = inet_addr("192.168.43.151");
          if (rxAddress.sin_addr.s_addr == INADDR_NONE) bail("bad address.\n");
          
          //inetSocketLength = sizeof(rxAddress);
          printf("FD returned by socket(): %d\n", rxSocket);
          
          testToBail = bind(rxSocket, (struct sockaddr *) &rxAddress, sizeof(rxAddress));
          if (testToBail == -1) bail("bind()");
          
          system("netstat -neopa | grep Recv-Q ");
          system("netstat -neopa | grep dgram ");
          
          int txSockLen;
          txSockLen = sizeof(txAddress);
        
            for(;;)
            {      
              testToBail = recvfrom(rxSocket, receiveDgramBuffer, sizeof(receiveDgramBuffer), 0, (struct sockaddr *) &txAddress, &txSockLen);
              if ( testToBail < 0) bail("recvfrom(2)");
              receiveDgramBuffer[testToBail] = 0; //NULL terminate
              printf("WE RECEIVED: %s", receiveDgramBuffer);
            }
            
        //testToBail = sendto(rxSocket, sendDgramBuffer, strlen(sendDgramBuffer), 0, (struct sockaddr *) &txAddress, inetSocketLength );
        
          shutdown(rxSocket, SHUT_RDWR);
        
          return 0;
        }
        ```
        
### Receiver Socket:
1. Transmit:

    ```
    gcc -c -D_GNU_SOURCE -Wall dgramReceiver.c 
    gcc dgramReceiver.o -o dgramReceiver.run
    dgramReceiver.run
    ```


    ```
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <errno.h>
    #include <string.h>
    #include <time.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    
    #define SERVER_SOCKET_IP "192.168.43.151"
    #define SERVER_SOCKET_PORT 9090
    
    
    static void bail(const char *on_what)
    {
        fputs(strerror(errno), stderr);
        fputs(": ",stderr);
        fputs(on_what,stderr);
        fputc('\n',stderr);
        exit(1);
    }
    
    
    void bytes(unsigned char * address,int num)
    {
      int n=num, i =0; 
      unsigned char* byte_array = address;
      while (i < n)
      {   
        printf("\|byte[%d]: \|\t",i);
        printf("\|%02X \|\t",(unsigned)byte_array[i]);
        printf("\|%c \|\t",(unsigned)byte_array[i]);
        printf("\|%d\n",(unsigned)byte_array[i]);
        i++;
      }   
    }
    
    
    
    int main(int argc, char **argv)
    {
        int testToBail;
        char *srvr_addr = NULL;
        struct sockaddr_in adr_inet; // AF_INET
        struct sockaddr_in adr_clnt; // AF_INET
        int inetSocketLength; // Length
        int inet_socket;
        char receiveDgramBuffer[512];	// Receive Buffer
        char sendDgramBuffer[512]="Hello World";					// Date/Time Result
        time_t dateTimeCurrent;			//
        struct tm dateTimeValues;	//
    
        if ( argc >= 2) srvr_addr = argv[1];
        else	srvr_addr=SERVER_SOCKET_IP;
        printf("Address is %s \n", srvr_addr );
    
        inet_socket = socket(AF_INET,SOCK_DGRAM,0);
        if (inet_socket == -1) bail("Failed to create a socket; see line: inet_socket=socket(AF_INET,SOCKET_DGRAM,0);");
    
        memset(&adr_inet, 0, sizeof(adr_inet));
        adr_inet.sin_family = AF_INET;
        adr_inet.sin_port = htons(SERVER_SOCKET_PORT);
        adr_inet.sin_addr.s_addr = inet_addr(srvr_addr);
    
        if (adr_inet.sin_addr.s_addr == INADDR_NONE) bail("bad address.\n");
    
        inetSocketLength = sizeof(adr_inet);
        printf("FD returned by socket(): %d\n", inet_socket);
    
        testToBail = bind(inet_socket, (struct sockaddr *) &adr_inet, inetSocketLength);
        if (testToBail == -1) bail("bind()");
        
        printf("\n");
        printf("struct sockaddr_in // 16-bytes\n");
        printf("{\n");
        printf("\tsa_family_t \tsin_family; \t//Address Family (big endian byte1 and byte0\n");
        printf("\tuint16_t \tsin_port; \t//Port Number (Big Endian) byte3 and byte2\n");
        printf("\tstruct in_addr \tsin_addr; \t//Internet Addres (Big Endian Order) byte 7 through byte 4\n");
        printf("\tunsigned char \tsin_zero[8]; \t//Pad Bytes\n");
        printf("}\n");
        bytes(&adr_inet, inetSocketLength);
        printf("\n");
        printf("\n");
        printf("\n");
    
        system("netstat -neopa | grep Recv-Q ");
        system("netstat -neopa | grep dgram ");
    
        for(;;)
        {
            inetSocketLength = sizeof(adr_clnt);
            testToBail = recvfrom(inet_socket, receiveDgramBuffer, sizeof(receiveDgramBuffer), 0, (struct sockaddr *) &adr_clnt, &inetSocketLength);
            if ( testToBail < 0) bail("recvfrom(2)");
            receiveDgramBuffer[testToBail] = 0; //NULL terminate
            printf("WE RECEIVED: %s", receiveDgramBuffer);
        }
        
    
    // testToBail = sendto(inet_socket, sendDgramBuffer, strlen(sendDgramBuffer), 0, (struct sockaddr *) &adr_clnt, inetSocketLength );
    
        shutdown(inet_socket, SHUT_RDWR);
    
        return 0;
    }
    
    ```

### Transmitter Socket:
1. Transmit:
    
    ```
    gcc -c -D_GNU_SOURCE -Wall dgramTransmit.c
    gcc dgramTransmit.o -o dgramTransmit.run
    ./dgramTransmit.run 
    ```
    

    
    ```
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <errno.h>
    #include <string.h>
    #include <time.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    
    #define SERVER_SOCKET_IP "192.168.43.151"
    #define SERVER_SOCKET_PORT 9090
    
    
    static void bail(const char *on_what)
    {
        fputs(strerror(errno), stderr);
        fputs(": ",stderr);
        fputs(on_what,stderr);
        fputc('\n',stderr);
        exit(1);
    }
    
    
    void bytes(unsigned char * address,int num)
    {
      int n=num, i =0; 
      unsigned char* byte_array = address;
      while (i < n)
      {   
        printf("\|byte[%d]: \|\t",i);
        printf("\|%02X \|\t",(unsigned)byte_array[i]);
        printf("\|%c \|\t",(unsigned)byte_array[i]);
        printf("\|%d\n",(unsigned)byte_array[i]);
        i++;
      }   
    }
    
    
    
    int main(int argc, char **argv)
    {
        int testToBail;
        char *serverAddress_p = NULL;
        struct sockaddr_in adr_srvr; // AF_INET
        struct sockaddr_in adr_clnt; // AF_INET
        int inetSocketLength; // Length
        int inet_socket;
        char sendDgramBuffer[512]="Hello World\n";					// Date/Time Result
    
    /*
        if ( argc >= 2) strncpy(sendDgramBuffer, argv[1], strlen(&argv[1]) );
        printf("STRING LEN: %d", strlen(sendDgramBuffer) );
        //sendDgramBuffer[strlen(sendDgramBuffer)]= '\n';
        sendDgramBuffer[strlen(sendDgramBuffer)]= 0;
        printf("ARGUMENT: %s", sendDgramBuffer);
    */		
        
        if ( argc >= 2) serverAddress_p = argv[1];
        else	
        serverAddress_p=SERVER_SOCKET_IP;
        printf("Address is %s \n", serverAddress_p );
    
        memset(&adr_srvr, 0, sizeof(adr_srvr));
        adr_srvr.sin_family = AF_INET;
        adr_srvr.sin_port = htons(SERVER_SOCKET_PORT);
        adr_srvr.sin_addr.s_addr = inet_addr(serverAddress_p);
    
        if (adr_srvr.sin_addr.s_addr == INADDR_NONE) bail("bad address.\n");
    
        inetSocketLength = sizeof(adr_srvr);
        printf("FD returned by socket(): %d\n", inet_socket);
    
        inet_socket = socket(AF_INET,SOCK_DGRAM,0);
        if (inet_socket == -1) bail("socket()");
        
        printf("\n");
        printf("struct sockaddr_in // 16-bytes\n");
        printf("{\n");
        printf("\tsa_family_t \tsin_family; \t//Address Family (big endian byte1 and byte0\n");
        printf("\tuint16_t \tsin_port; \t//Port Number (Big Endian) byte3 and byte2\n");
        printf("\tstruct in_addr \tsin_addr; \t//Internet Addres (Big Endian Order) byte 7 through byte 4\n");
        printf("\tunsigned char \tsin_zero[8]; \t//Pad Bytes\n");
        printf("}\n");
        bytes(&adr_srvr, inetSocketLength);
        printf("\n");
        printf("\n");
        printf("\n");
    
        testToBail = sendto(inet_socket, sendDgramBuffer, strlen(sendDgramBuffer), 0, (struct sockaddr *) &adr_srvr, sizeof(adr_srvr));
        if ( testToBail < 0) bail("sendto(2)");
    
        shutdown(inet_socket, SHUT_RDWR);
    
        return 0;
    }
    
    ```
    