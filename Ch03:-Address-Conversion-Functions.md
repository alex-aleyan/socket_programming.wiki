
### Here you learn how to set up an address from a C string with varying addresses.

  * Classes of internet addresses
  * IP netmasks
  * Private and reserved IP numbers
  * Functions that convert IP numbers

### Internet IP Numbers: the design of an IP address:
1. The IP number consists of four decimal values separated by decimal points (dotted-quad notation aka dotted-decimal notation).
1. Each decimal value represents the unsigned value of one byte (8 bits which restricts each byte to a range of 0 to 255) in network byte sequence (most significant bytes appear first).
1. Highest possible value: 255.255.255.255 and lowest possible value 0.0.0.0

### Internet Address Classes:
1. Consists of:
    1. Network number (aka subnet; most significant bits when in Big Endian for 192.128.40.20/24 it's 192.128.40 ): identifies the network where the host can be.
    1. Host number (least significant bits; least significant bits when in Big Endian for 192.128.40.20/24 it's .20 ): identifies one host (your PC, for example) out of several on that particular network.
1. IP Numbers are broken into next Internet Address Classes:
    
    |  Class        |  Lowest   |  Highest        |  Network Bits    |  Host Bits       |
    | ------------- | --------- | --------------- | ---------------- | ---------------- |
    | A             | 0.0.0.0   | 127.255.255.255 | 08 (NN.HH.HH.HH) | 24 (NN.HH.HH.HH) |
    | B             | 128.0.0.0 | 191.255.255.255 | 16 (NN.NN.HH.HH) | 16 (NN.NN.HH.HH) |
    | C             | 192.0.0.0 | 223.255.255.255 | 24 (NN.NN.NN.HH) | 08 (NN.NN.NN.HH) |
    | D (multicast) | 224.0.0.0 | 239.255.255.255 | N/A              | N/A              |
    | E             | 240.0.0.0 | 247.255.255.255 | N/A              | 8                |
    
1. Class:
    1. Class **A,B**, and **C** define specific IP Addresses of hosts.
    1. Class **D** and **E** addresses allow **no host bits**.
        1. Class **D** addresses specify **multicasting** where the **first 28 bits** (speaking in Little Endian terms) determine the **multicast group**.
        1. The 27 bits of the Class E are reserved.

### Understanding Netmask Values:
1. **network ID** is specified in the most significant bits of the address.
1. **host ID** is specified by the least significant bits of the same address.
1. **netmask** is simply the value that you would "bit-wise and" with the IP address to leave only the **network ID**. Ex: 192.168.9.1 & FF.FF.FF.00 will give 192.168.9.0).
1. Tip: people use the terms net and subnet interchangeably. Technically speaking, these terms represent two distinctly different **Network ID** values. The use **network ID** term instead since it's the generic term of **net** and **subnet**.
1. Withing IPv4 number, it's possible to further subdivide the **Host ID** as the **Subnetwork ID** (MSb of Host ID) and the **Final Host ID** (LSb of Host ID):
    1. Network ID(Net ID) & Host ID(Subnet ID & Final Host ID): NetID & SubnetID & FinalHostID
    1. When **Subnetting** is in use, the network mask will differ from the ones presented in this chapter.
1. Next **netmasks** are used per Network Class (Class A, b and C are shown):
    
    | Class | Lowest    | The value of the 2 Most Significant Bits | Highest         | Network Bits  |
    | ----- | --------- | ---------------------------------------- | --------------- | ------------- |
    | A     | 0.0.0.0   | (00-01)                                  | 127.255.255.255 | 255.0.0.0     |
    | B     | 128.0.0.0 | (10-10)                                  | 191.255.255.255 | 255.255.0.0   |
    | C     | 192.0.0.0 | (11-11)                                  | 223.255.255.255 | 255.255.255.0 |
    

    
    ```
    /* netmask.c:
      * *
      * * Classify an IP address:
      * */
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    
    int main(int argc,char **argv) 
    {
      int x; /* Index variable */
      struct sockaddr_in adr_inet;/* AF_INET */
      int len_inet; /* length */
      unsigned msb; /* Most significant byte */
      char class;
      char *netmask;
      static struct 
      {
            unsigned char ip[4];
      } 
      addresses[] =		{
                                    { { 44,135,86,12 } },							//address[0]
                                    { { 127,0,0,1 } },								//address[1]
                                    { { 172,16,23,95 } },							//address[2]
                                    { { 192,168,9,1 } }					};		//address[3]
      
      for ( x=0; x<4; ++x ) 
      {
      /*
        * * Set up the socket address, to
        * * demonstrate how to classify it:
        * */
      memset(&adr_inet,0,sizeof adr_inet);
      adr_inet.sin_family = AF_INET;
      adr_inet.sin_port = htons(9000);
      memcpy(&adr_inet.sin_addr.s_addr, addresses[x].ip,4); // for x=0 address[0] is copied, for x=1 address[1] is copied...
      len_inet = sizeof adr_inet;
      
      /*
        * * Classify this address:
        * *
        * * 1. Get the Most Significant Byte
        * * 2. Classify by that byte
        * */
      msb = *(unsigned char *)	&adr_inet.sin_addr.s_addr;
      
      if ( (msb & 0x80) == 0x00 ) {
            class = 'A';
            netmask = "255.0.0.0"; } 
      else if ( (msb & 0xC0) == 0x80 ) {
            class = 'B';
            netmask = "255.255.0.0";}
    else if ( (msb & 0xE0) == 0xC0 ) {
            class = 'C';
            netmask = "255.255.255.0";} 
      else if ( (msb & 0xF0) == 0xE0 ) {
            class = 'D';
            netmask = "255.255.255.255";} 
      else {
            class = 'E';
            netmask = "255.255.255.255";}
      
      printf("Address %u.%u.%u.%u is class %c "	"netmask %s\n",	addresses[x].ip[0],	addresses[x].ip[1],	addresses[x].ip[2],	addresses[x].ip[3],	class,	netmask);
      }
      
    return 0;
    }
    ```
    

### Allocating IP Addresses:
1. **InterNIC** is the organization that allocated IP addresses to various individuals and groups.
1. some ranges of IP addresses have been set aside for:
    1. private use as **Private IPs**.
    1. special use.

### Private IPs:
1. Normally IP Addresses are registered as globally unique addresses by InterNIC at rs.internic.net
1. If the system not connected to Internet, you can use **Private IPs**.
1. Next IP addresses can be used as **Private IP Numbers** on you local network that's not connected to the outside world (RFC 1597):

    
    | Class | Lowest Private IP | Highest Private IP | Netmask       |
    | ----- | ----------------- | ------------------ | ------------- |
    | A     | 10.0.0.0          | 10.255.255.255     | 255.0.0.0     |
    | B     | 172.16.0.0        | 172.31.255.255     | 255.255.0.0   |
    | C     | 192.168.0.0       | 192.168.255.255    | 255.255.255.0 |
    

    1. **Class A**: allows for one network 10. (without subnetting), but a very large total number of hosts 0.0.0 through 255.255.255 (16777216 hosts).
    1. **Class B**: allows for large number of networks 172.16. through 172.31. , and a large number of hosts .0.0 through .255.255 (65536 hosts).
    1. **Class C**: is sufficient if the total number of networks (192.168.0. through 192.168.255) and hosts (.0 through .255) is small.

### Reserved IP Numbers
1. There is a large number of **reserved IP** numbers and these blocks are listed in **RFC 1166**

### Manipulating IP Numbers:
1. Conversion Functions ease the programming burden of turning IP numbers in string form into usable socket addresses
1. **inet_addr()** :
    
    ```
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    unsigned long inet_addr(const char *string);
    ```
    

    1. Accepts an input C string argument string and parses the dotted-quad notation into a 32-bit Internet address value. 
    1. The 32-bit value returned is in network byte order (do not use htonl on the returned value).
    1. If the input argument string does not represent a valid dotted-quad address, the value **INADDR_NONE** is returned.
    1. this function does not establish a reason code in **errno** when **INADDR_NONE** is returned. So, do not test errno or report it when an error indication **INADDR_NONE** is returned by this function.
    1. Avoid using **inet_addr(3)** in new programs. The inet_addr(3) function has the limitation that it returns the value INADDR_NONE if the input argument is an invalid IP number. The limitation is that it also returns the valueINADDR_NONE if you pass it the valid IP address of 255.255.255.255.
    1. Use the function **inet_aton()** instead of **inet_addr()**.
    
    ```
    /* inetaddr.c:
      * *
      * * Example using inet_addr(3):
      * */
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <errno.h>
    #include <string.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    /*
      * * This function reports the error and
      * * exits back to the shell:
      * */
    static void bail(const char *on_what) {
            fputs(on_what,stderr);
            fputc('\n',stderr);
    exit(1);
    }
    
    int main(int argc,char **argv) {
      int z;
      struct sockaddr_in adr_inet;			/* AF_INET */
      int len_inet;																		/* length */
      int sck_inet;																		/* Socket */
      
      /* Create a Socket */
      sck_inet = socket(AF_INET,SOCK_STREAM,0);
      
      if ( sck_inet == -1 )	bail("socket()");
      
      /* Establish address */
      memset(&adr_inet,0,sizeof adr_inet);
      
      adr_inet.sin_family = AF_INET;
      adr_inet.sin_port = htons(9000);
      
    //	printf("inet_addr(\"127.0.0.5\"): %04x \n", inet_addr("127.0.0.5"));
      adr_inet.sin_addr.s_addr =	inet_addr("127.0.0.5");
      //adr_inet.sin_addr.s_addr =	inet_addr("255.255.255.255"); // broadcast address which does not work with inet_addr(); use inet_aton() instead
    
      printf("inet_addr(\"127.0.0.5\"): %04x \n", adr_inet.sin_addr.s_addr);
      
      if ( adr_inet.sin_addr.s_addr == INADDR_NONE )
      {		
            printf("The INADDR_NONE macro is %04x\n", INADDR_NONE);
            printf("inet_addr(\"127.0.0.5\") returned: %04x \n", adr_inet.sin_addr.s_addr);
            bail("bad address.");
      }
    
      len_inet = sizeof(adr_inet);
      
      /* Bind it to the socket */
      z = bind(sck_inet,	(struct sockaddr *)&adr_inet,	len_inet);
      
      if ( z == -1 )	bail("bind()");
      
      /* Display our socket address */
      system("netstat -pa --tcp | grep 03LST02");
      system("lsof -i tcp | grep inetaddr");
      //sleep(2);
    return 0;
    }
    ```
    
    
1. **inet_aton()** which converts asci to network:
    
    ```
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    int inet_aton(const char *string, struct in_addr *addr);
    ```
    
    1. an improved way to conver an **ASCII string IP number** into a **32-bit networked sequenced IP number**.
    1. **inet_aton()** accepts **2 arguments**:
        1. **const char *string** contains the ASCII represenatation of the dotted-quad IP number.
        1. **struct in_addr *addr** contains the structure to be updated with the new IP Address. Remember:
        
        ```
        struct sockaddr_in 
        {
        sa_family_t sin_family;    /* Address Family (Big Endian Order): byte1 and byte0*/
        uint16_t sin_port;         /* Port Number (Big Endian Order): byte3 and byte02/
        struct in_addr sin_addr;   /* Internet address (Big Endian Order): byte7 through byte04 */
        unsigned char sin_zero[8]; /* Pad bytes */
        };
        ```
        
    1. Thus, for a socket declared as **sockaddr_in my_addr** we need:
        
        ```
        inet_aton("127.0.0.23", &(my_addr.sin_addr) );
        ```
        
    1. The return value of the function is nonzero (true) if the conversion succeeds.
    1. The return value 0 (false) is if the input address is incorrect.
    1. no error code established in errno, so its value should be ignored.
    1. The function provides it's output through the second argument which is the pointer to **my_addr.sin_addr** for the **sockaddr_in my_addr** object:
    
    ```
    /* inetaddr.c:
      * *
      * * Example using inet_addr(3):
      * */
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <errno.h>
    #include <string.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    /*
      * * This function reports the error and
      * * exits back to the shell:
      * */
    static void bail(const char *on_what) {
            fputs(on_what,stderr);
            fputc('\n',stderr);
    exit(1);
    }
    
    int main(int argc,char **argv) {
      int z;
      struct sockaddr_in adr_inet;			/* AF_INET */
      int len_inet;																		/* length */
      int sck_inet;																		/* Socket */
      
      /* Create a Socket */
      sck_inet = socket(AF_INET,SOCK_STREAM,0);
      
      if ( sck_inet == -1 )	bail("socket()");
      
      /* Establish address */
      memset(&adr_inet,0,sizeof adr_inet);
      
      adr_inet.sin_family = AF_INET;
      adr_inet.sin_port = htons(9000);
      
      if ( !inet_aton("127.0.0.23", &adr_inet.sin_addr) )
      {		
        printf("adr_inet.sin_addr: %04x\n", adr_inet.sin_addr);
        printf("inet_addr(\"127.0.0.5\") returned: %04x \n", adr_inet.sin_addr.s_addr);
        bail("bad address.");
      }
    
      printf("adr_inet.sin_addr: %04x\n", adr_inet.sin_addr) ;
    
      len_inet = sizeof(adr_inet);
      
      /* Bind it to the socket */
      z = bind(sck_inet,	(struct sockaddr *)&adr_inet,	len_inet);
      
      if ( z == -1 )	bail("bind()");
      
      /* Display our socket address */
      system("netstat -pa --tcp | grep 03LST03");
      system("lsof -i tcp | grep 03LST03");
      //sleep(2);
    return 0;
    }
    ```
    
1. **inet_ntoa()** which coverts network to ASCII:
    
    ```
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    int *inet_ntoa(struct in_addr *addr);
    ```
    
    ```
    struct sockaddr_in addr; /* Socket Address */
    printf("IP ADDR: %s\n", inet_ntoa(addr.sin_addr));
    ```

    1. Used to convert the **network sequenced 32-bit Socket Address** into the **dotted-squad notation**.
    1. Especially useful when a **Socket Address** represent the address of:
        1. a user that connected to your server.
        1. a sender of a UDP packet.
    1. the function requires only one input **struct in_addr addr** which is the internal part of the **struct sockaddr_in**.
    1. The function copies the content of the **struct in_addr add** pointer to function's internal static buffer (exists after function call is complete) and returns the pointer to its internal buffer!
        
        ```
        // Example 3.5. inetntoa.c—Demonstration of inet_ntoa(3) Function
        /* inetntoa.c:
        *
        * Example using inet_ntoa(3):
        */
        #include <stdio.h>
        #include <unistd.h>
        #include <stdlib.h>
        #include <sys/types.h>
        #include <sys/socket.h>
        #include <netinet/in.h>
        #include <arpa/inet.h>
        
        int main(int argc,char **argv) 
        {
        struct sockaddr_in adr_inet;/* AF_INET */
        int len_inet; /* length */
        
        /*
        * Establish address (pretend we got
        * this address from a connecting
        * client):
        */
        
        memset(&adr_inet,0,sizeof(adr_inet));
        
        adr_inet.sin_family = AF_INET;
        adr_inet.sin_port = htons(9000);
        
        if ( !inet_aton("127.0.0.23", &adr_inet.sin_addr) )
        {
        puts("bad address.");
        }
        
        len_inet = sizeof adr_inet;
        
        /*
        * Demonstrate use of inet_ntoa(3):
        */
        printf("The IP Address is %s\n", inet_ntoa(adr_inet.sin_addr));
        
        return 0;
        }
        ```
        
1. **inet_network()** converts **ASCII dotted-quad IP** into **32-bit host-ordered** value:
    
    ```
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    unsigned long inet_network(const char *addr);
    ```
    
    1. takes a single input **const char *addr** pointer to an ASCII string.
    1. returns a 32-bit value of IP address in host-ordered format.
    1. if the input value is malformed, the function returns **0xFFFF_FFFF**
    1. used to apply a mask to an **IP Address** (extracting **network address** from an **IP Address**).
    
    ```    
    <code>
    /* network.c:
    *
    * Example using inet_network(3):
    */
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    int main(int argc,char **argv)
    {
    int x;
    const char *addr[] = {
    "44.135.86.12",
    "127.0.0.1",
    "172.16.23.95",
    "192.168.9.1"
    };
    
    unsigned long net_addr;
    
    for ( x=0; x<4; ++x ) 
    {
    net_addr = inet_network(addr[x]);
    printf("%14s = 0x%08lX net 0x%08lX\n",
    addr[x],net_addr,
    (unsigned long)htonl(net_addr));
    }
    
    return 0;
    }
    ```
    
1. **inet_lnaof()** converts **Network Byte** ordered **IP number** contained in a socket address to **Host ID number** in the **Host endian order** with the **Network ID** removed:
    
    ```
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    unsigned long inet_lnaof(struct in_addr addr);
    
    ```
    
    ```
    struct sockaddr_in addr; /* Socket Address */
    unsigned long host_id; /* Host ID number */
    host_id = inet_lnaof(addr.sin_addr);
    ```
    

    1. allows determining the Host ID portion of the address without determining the **Class** of the **IP Number**.
    1. the input is the **Network endian** ordered IP Number **struct in_addr addr** straight from the **struct sockaddr_in addr**.
    1. the returned value is the **host-endian** ordered **Host ID**.

7. **inet_netof()** same as **inet_lnaof()** but returns the **Network ID** instead of **Host ID**.
    
    ```
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    unsigned long inet_netof(struct in_addr addr);
    ```
    

    
    ```
    struct sockaddr_in addr; /* Socket Address */
    unsigned long net_id; /* Network ID number */
    net_id = inet_netof(addr.sin_addr);
    ```
    

    1. the input is the **Network endian** ordered IP Number **struct in_addr addr** straight from the **struct sockaddr_in addr**.
    1. return values are the **Host endian ordered** **Network ID** bits shifted right 172.16.23.95 -> 0.0.172.16 in order to eliminate the host ID bits.

8. **inet_makeaddr()** used to create an **IP Address** by consolidating a provided **Network ID** and **Host ID** values:
    
    ```
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    struct in_addr inet_makeaddr(int net,int host);
    ```
    
    1. The **int net** argument is the hex value of the **right-justified Network ID** in the **Host-endian** order as returned by inet_netof() function.
    1. The **int host** argument is the hex value of the **Host ID** in **host-endian** order as returned from the function **inet_lnaof()**.
    1. The **return value** is the **struct in_addr** member of the **sockaddr_in socket** address.
    
    ```
    /* makeaddr.c:
      * *
      * * Demonstrate inet_lnaof, inet_netof
      * * and inet_makeaddr(3) functions;
      * */
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    
    int main(int argc,char **argv) {
      int x;
      struct sockaddr_in adr_inet;/* AF_INET */
      const char *addr[] = {	"45.135.86.12", //array of pointets where each pointer points to each ascii string
                                          "127.0.0.1",
                                          "172.16.23.95",
                                          "192.168.9.1" };
      unsigned long net, hst;
      
      for ( x=0; x<4; ++x ) 
      {
        /*
          * * Create a socket address:
          * */
        memset(&adr_inet,0,sizeof adr_inet);
        adr_inet.sin_family = AF_INET;
        adr_inet.sin_port = htons(9000);
        if ( !inet_aton(addr[x], &adr_inet.sin_addr) )
        {
              puts("bad address.");
        }
      
        /*
          * * Split address into Host & Net ID
          * */
        hst = inet_lnaof(adr_inet.sin_addr);
        net = inet_netof(adr_inet.sin_addr);
        
        printf("%14s : net=0x%08lX host=0x%08lX\n",		inet_ntoa(adr_inet.sin_addr),net,hst);
        
        /*
          * * Zero the address to prove later that
          * * we can reconstruct this value:
          * */
        memset(&adr_inet,0,sizeof adr_inet);
        adr_inet.sin_family = AF_INET;
        adr_inet.sin_port = htons(9000);
        
        adr_inet.sin_addr = inet_makeaddr(net,hst);
        
        /*
          * * Now display the reconstructed
          * * address:
          * */
        printf("%14s : %s\n\n", "inet_makeaddr", inet_ntoa(adr_inet.sin_addr));
      }
    
    return 0;
    }
    ```


