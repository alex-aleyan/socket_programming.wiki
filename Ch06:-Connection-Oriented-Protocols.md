### The 2 modes of communication for sockets:
* connection (tcp/ip a.k.a. STREAMING)
* connectionless (udp/ip a.k.a DGRAM)

### FILE OF INTEREST /etc/services:
* ```/etc/services``` maps **Service** to **Port Number** and **Protocol (TCP|UDP)**
    * view ```/etc/services```
        
        ```
          # service-name  port/protocol  [aliases ...]   [# comment]
          22 
          23 tcpmux          1/tcp                           # TCP port service multiplexer
          374 nfs             2049/tcp        nfsd shilp      # Network File System
        ```
        
* The ```_PATH_SERVICES``` macro from netdb.h returns the path to ```/etc/services```:
    
    ```
    #include <netdb.h>
    printf("File is path '%s'\n", _PATH_SERVICES);
    ```
    
* ```struct servent getservent()``` 
  * returns a pointer to a structure that represents one entry in ```/etc/services```;
  * returns **NULL** once end of file is reached.
      
      ```
      #include <netdb.h>
      struct servent *getservent(void);
      ```
      
* The ```struct servent``` has the next layout:
    
    ```
    struct servent {
      char *s_name;      /* official service name */
      char **s_aliases;  /* alias list */
      int s_port;        /* port number in Network Byte Order (Big Endian) use htons(ptr->s_port)*/
      char *s_proto;     /* protocol to use in NETWORK BYTE ORDER (big endian)!*/
    }
    ```
    
* The function ```void setservent(int stayopen);``` rewinds the file opened by ```getservent()```.
  * non zero argument is TRUE and indicates that the file to be rewound and kept opened.
  * zero argument is FALSE and file is rewound by closing and reopening the file (inefficient).
    
    ```
    #include <netdb.h>
    void setservent(int stayopen);
    ```
    
* The function ```void endservent(void);``` closes the file opened by ```getservent()```. Help to keep the number of File Descriptors low.
    
    ```
    #include <netdb.h>
    void endservent(void);
    ```
    
* The function ```struct servent *getservbyname(const char *name, const char *proto);```
  * the value returned is NULL is the service cannot be found.
  * the value returned is a pointer to a structure servent is returned if service was found.
  * the pointer returned is valid until the next call to the same function!
      
      ```
      struct servent *sp;
      
      sp = getservbyname("telnet","tcp");
      if ( !sp )
        abort(); /* No such service! */
      ```
      
* The function ```struct servent *getservbyport(int port, const char *proto);``` looks up service by port and protocol.
* the value returned is NULL is the service cannot be found.\
* the value returned is a pointer to a structure servent is returned if service was found.
* the pointer returned is valid until the next call to the same function!
    
    ```
    #include <netdb.h>
    
    struct servent *getservbyport(int port, const char *proto);
    ```
    
### FILE OF INTEREST /etc/protocols:
* ```/etc/protocols```
* contains various Internet Protocols and their values.
    
    ```
    igmp  2 IGMP    # internet group management protocol
    .
    .
    .
    tcp 6 TCP   # transmission control protocol
    .
    .
    .
    udp 17  UDP   # user datagram protocol
    ```
    
* The function ```struct protoent *getprotoent(void);``` returns one entry from /etc/protocols per call.
  * the value returned is NULL is the service cannot be found.
  * the value returned is a pointer to a structure servent is returned if service was found.
  * the pointer returned is valid until the next call to the same function!
    
    ```
    struct protoent {
      char *p_name; /* official protocol name */
      char **p_aliases; /* alias list */
      int p_proto; /* protocol number same in /usr/include/netinet/in.h and /etc/protocols */
    }
    ```
    
* The function ```void getprotoent(int stayopen);``` can be used to rewound the getprotoent()
  * non zero argument is TRUE and indicates that the file to be rewound and kept opened (best performance).
  * zero argument is FALSE and file is rewound by closing and reopening the file.(inefficient).
    
    ```
    #include <netdb.h>
    
    void setprotoent(int stayopen);
    ```
    
* The function void endprotoent(void); closes the file opened by getprotoent(). Help to keep the number of File Descriptors low.
    
    ```
    #include <netdb.h>
    void endprotoent(void);
    ```
    
* The function ```struct protovent *getprotobyname(const char *name);```
  * the value returned is NULL if the service cannot be found.
  * the value returned is a pointer to a structure protoeng is returned if service was found.
  * the pointer returned is valid until the next call to the same function!
    
    ```
    #include <netdb.h>
    struct protoent *getprotobyname(const char *name);
    ```
    
* The function ```struct protoent *getprotobynumber(int proto);```
  * accepts the protocol number as the input argument
  * returns the pointer to a protoent structure if a match is found.
  * returns the NULL pointer if the protocol is not known by the mini-database.
  * the pointer returned is valid until the next call to the same function!
### Benefits:
* connectionless-oriented communication is simpler and more flexible.
* after the connection has been established, the socket can only communicate with the connected endpoint.
* Does not suffer from Lost Pockets like UDP does.
  * TCP/IP will notice when packets are lost.
  * When packet errors are reported, the TCP/IP protocol can immediately respond with retransmissions. 
  * if an acknowledgement is missing, causing a timeout, the TCP/IP protocol takes steps to ensure that the data is re-transmitted to its destination.
* Timeouts do not occur and retransmissions is not required as a result.
* The problem of Duplicated packets is resolved automatically by TCP/IP protocol.
* The problem of Packets received out of sequence is resolved automatically by TCP/IP protocol.
* Flow control
* Opening TCP socket is Like opening a file; your program can:
  * Establish a TCP/IP connection with a remote socket.
  * Transmit large amounts of data.
  * Close the socket.

### README.txt:
    
    ./streamServer.run &
    telnet 127.0.0.1 9099
  
    ./streamServer.run '*' &
    telnet 192.168.40.14 9099
    telnet localhost 9099
  
    ./streamServer.run 192.168.40.14 &
    telnet 192.168.40.14 9099
    
### makefile:
    
    ```
    #use this compiler:
    CC=gcc
    CC_OPTIONS=-v -Wall -W 
    SERVER_TARGET=streamServer.run
    SERVER_SRC=streamServer.c
    CLIENT_TARGET=streamClient.run
    CLIENT_SRC=streamClient.c
    
    #Create macro for header files' incude directory
    H_INCLUDES=./../../include
    #Implements next wildcard: ./mylib/includes/h_files/*c
    H_SOURCE=$(wildcard $(H_INCLUDES)/*.h)
    
    all: server client
    #all: $(CLIENT_SRC)
    
    server:
    	$(CC) $(CC_OPTIONS) -I$(H_INCLUDES) $(SERVER_SRC) -o $(SERVER_TARGET)
    
    client:
    	$(CC) $(CC_OPTIONS) -I$(H_INCLUDES) $(CLIENT_SRC) -o $(CLIENT_TARGET)
    
    clean : 
    #rm -f $(SERVER_TARGET) $(CLIENT_TARGET)
    	rm -f *.run
    ```
    
### streamServer.c:
    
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
    #include <netdb.h>
    #include "func.h"
    
    #ifdef DEBUG
    #define BYTES
    #endif
    
    #define SERVER_SOCKET_IP "127.0.0.1"
    #define SERVER_SOCKET_PORT "9099"
    
    
    /*
      * 1. Looks up the daytime service for the tcp protocol.
      * 2. Connects to your PC's daytime server, using tcp.
      * 3. Reads the server date and time string that it sends back to your socket.
      * 4. Reports the data and time string to your terminal session.
      * 5. Closes the socket and exits back to the shell.
    */
    
    int main(int argc, char **argv)
    {
      
        int succ_or_fail;			
        char *srvr_addr = SERVER_SOCKET_IP;
        char *srvr_port = SERVER_SOCKET_PORT;
        struct sockaddr_in adr_srvr; // AF_INET server's address
        struct sockaddr_in adr_clnt; // AF_INET client's address
        int len_inet;					// Length of IP address (4 bytes X.X.X.X)
        int listen_sock;		// Server's Listening Socket
        int conn_sock;				// Server to Client Connect Socket
        int num_of_bytes; // Number of bytes sent from Server to Client
        time_t time_date; // Current time and date
        char dtbuf[128];		// DateTime info
        
        if (argc >= 2)	srvr_addr = argv[1];	// cli provides address
        if (argc >= 3)	srvr_port = argv[2]; // if port provided as 2nd arg via cli
    
        listen_sock = socket(PF_INET, SOCK_STREAM, 0);
        if (listen_sock == -1) bail("bailing at socket() on line __LINE__");
    
      // Create a Listen Server Socket Address:
        memset(&adr_srvr, 0, sizeof(adr_srvr) );
      adr_srvr.sin_family = AF_INET;
        adr_srvr.sin_port = htons(atoi(srvr_port));
      if (strcmp(srvr_addr, "*") != 0){ //
            adr_srvr.sin_addr.s_addr = inet_addr(srvr_addr);
            if (adr_srvr.sin_addr.s_addr == INADDR_NONE ) bail("bad address."); }
        else	adr_srvr.sin_addr.s_addr = INADDR_ANY; // bind to any  any address
    
      // Bind the Server Address:
        len_inet = sizeof(adr_srvr);
        succ_or_fail = bind(listen_sock, (struct sockaddr * ) &adr_srvr, len_inet);
        if ( succ_or_fail  == -1 ) bail("bailing at bind() on line __LINE__");
    
        succ_or_fail = listen(listen_sock, 10);
        if ( succ_or_fail  == -1 ) bail("bailing at listen() on line __LINE__");
    
        //The Server Loop starts here:
        for (;;){
            len_inet = sizeof(adr_clnt);
    //				printf("listen_sock: %d\n", listen_sock);
    //				printBytes(&adr_clnt, 16);
    //				printf("&len_inet: %d\n", len_inet);
            conn_sock = accept(listen_sock, (struct sockaddr *) &adr_clnt, &len_inet);
            if ( conn_sock == -1) bail("bailing at accept() on line __LINE__");
    
            //Generate a time stamp:
            time(&time_date);
            num_of_bytes = (int) strftime(dtbuf, sizeof(dtbuf),"%A %b %d %H:%M:%S %Y\n", localtime(&time_date));
    
            succ_or_fail = write(conn_sock, dtbuf, num_of_bytes);
            if ( succ_or_fail == -1) bail("bailing at write() on line __LINE__");
    
            close(conn_sock);
        } 
    }
    
### streamClient.c:
    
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
    #include <netdb.h>
    #include "func.h"
    
    #ifdef DEBUG
    #define BYTES
    #endif
    
    #define SERVER_SOCKET_IP "192.168.40.14"
    #define SERVER_SOCKET_PORT "9099"
    
    
    /*
      * 1. Looks up the daytime service for the tcp protocol.
      * 2. Connects to your PC's daytime server, using tcp.
      * 3. Reads the server date and time string that it sends back to your socket.
      * 4. Reports the data and time string to your terminal session.
      * 5. Closes the socket and exits back to the shell.
    */
    
    int main(int argc, char **argv)
    {
      
        int succ_or_fail;							//return value of connect() func; successful if 0, failed if -1
        char *srvr_addr = NULL;	//actual IP X.X.X.X of the server (in our case it will be loopback if 127.0.0.1) in Little Endian Format.			
        char *srvr_port = NULL;	//actual IP X.X.X.X of the server (in our case it will be loopback if 127.0.0.1) in Little Endian Format.			
    
        /* struct sockaddr_in 
          * {
          *  sa_family_t sin_family;    // Address Family (Big Endian Order): byte1 and byte0
        *  uint16_t sin_port;         // Port Number (Big Endian Order): byte3 and byte02
          *  struct in_addr sin_addr;     // Internet address (Big Endian Order): byte7 through byte04 
          *	 unsigned char sin_succ_or_failero[8];  // Pad bytes 
        *	}; */
        struct sockaddr_in adr_srvr;		// AF_INET
        int len_of_IP_addr;											// Length of the IP Address (127.0.0.1 yields 4 bytes)
        int client_sock_fd;											//The file descriptor to the socket created using socket() function: 
        int numOfCharsRcvd;
    
        /* struct servent 
        * {
        * 		char *s_name;						// official service name
        * 		char **s_aliases;		// alias list
        * 		int s_port;								// port number
        * 		char *s_proto;					// protocol to use
        * } */
        struct servent *sp; //service entry
        
        char dtbuf[128];	// Received Data from date/time service on the server
    
        // if cmd line args provided, the second arg provides the address, else use default address:
        if (argc >= 2) srvr_addr = argv[1];
        else srvr_addr = SERVER_SOCKET_IP;
        if (argc >= 3) srvr_port = argv[2];
        else srvr_port = SERVER_SOCKET_PORT;
    
        // Create a server socket address:
        // Clean up addr_srvr:
        memset(&adr_srvr, 0, sizeof(adr_srvr));
        // Domain = IP Address:
        adr_srvr.sin_family = AF_INET;
        // Port = daytime's Port number obtained using getservbyname():
        adr_srvr.sin_port = htons(atoi(srvr_port)); 
        // Actual IP Address in Big Endian Order:
        adr_srvr.sin_addr.s_addr = inet_addr(srvr_addr);
        
        //
        if ( adr_srvr.sin_addr.s_addr == INADDR_NONE ) bail("bad address.");
    
        len_of_IP_addr = sizeof(adr_srvr);
    
        //Create socket:
        client_sock_fd = socket(PF_INET, SOCK_STREAM,0);
        if (client_sock_fd == -1) bail("socket()");
    
        // Connect created socket to the daytime service
        succ_or_fail=connect(client_sock_fd, &adr_srvr, sizeof(adr_srvr));
        if (succ_or_fail==-1) bail("connect(2)");
        // Remember read() returns leng of string received
        numOfCharsRcvd = read(client_sock_fd, &dtbuf, sizeof(dtbuf)-1);
        if (numOfCharsRcvd == -1) bail("read(2)");
    
        // Terminate the buffer's string with the NULL
        dtbuf[numOfCharsRcvd] = 0;
        printf("Date & Time is: %s\n", dtbuf);
    
        close(client_sock_fd);
    
        putchar('\n');
    
        return 0;
    }
    