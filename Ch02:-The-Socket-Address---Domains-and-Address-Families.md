### Objective:
1. What are the **Address Families**.
1. How to form **Socket Addresses**.
1. Difference between **big-endian** and **little-endian** byte ordering.
1. What is an **Abstract Local Address** and how to form an **Abstract Local Address**.
1. When **Socket Addresses** are not required.

### Nameless Sockets:
1. Sockets do not always need to have an address like two red telephones between 2 countries.
1. The **socketpair(2)** function creates two sockets that are connected to each other without addresses. 
1. They are **"nameless" sockets**

### Anonymous Calls:
    1. In practice, the **local socket** establishing the connection d.n. have to have an **address**.
    1. To contact the **remote socket**, the **local socket** must know the **address** of the **remote socket**.
    1. Thus __the established connection has an **addressless local socket** talking to a **remote socket** with an **address**__.
### Generating Addresses
1. When you don't care what the **local address** is, but your program needs to communicate to a service(like RDBMS database server).
1. The **local address** is only required for the duration of the communication. 
1. Since allocating **fixed addresses** increases network administration work, **address generation** is used when available.

### Understanding Domains:

1. The **domain** argument can take on **AF_LOCAL** or **AF_UNIX** values (enums) where:
    1. **AF_** prefix indicates the **Address Family** to be used. See **Chapter 4 "Socket Types and Protocols"**
    1. **AF_LOCAL** or **AF_UNIX** both are identical and specify that the address will be formed according to **Local UNIX address rules** (local socket).
    1. **AF_INET** indicates the address will conform to **IP Address rules** (network socket).
    1. **AF_X25**
    1. **AF_APPLETALK** linux AppleTalk protocol implementation\\
1. **PF_ **prefix, **PF_LOCAL** ??? 
1. Different **Address Families** have different **format** and **physical layouts**
1. The **protocol** argument of **socketpair(int domain, int type, int protocol, int fd[2])** and **socket()** commands allows the Operating System to choose other protocols than **TCP/IP** to be used for the selected **domain**.
    1. The **protocol** argument is normally specified as **0** allowing the **Operating System** to choose the correct **default protocol** to be used for the **domain** chosen by the domain argument.
    
    ```
    #include <sys/types.h>
    #include <sys/socket.h>
    int socketpair(int domain, int type, int protocol, int sv[2]);
    ```
    
### Forming Socket Addresses:
1. Each communication protocol specifies its own format for its networking address.
1. **Address Family** is used to indicate which **Type of Addressing** is being used:
    1. **AF_INET** indicates that the address will conform to **IP address** rules.
1. Further we examine the format and the physical layout of various address families.

### Generic Socket Addresses:===
1. Because the BSD socket interface was developed ANS C Standard, there was no (void *) data pointer which would allows type casting of the Socket Address.
1. As a result of (1), the BSD solution defines a generic address structure which is defined by the C language statement:
    
    ```
    struct sockaddr {         /* new type named sockaddr (16 byte header) which is the Link Layer?? */
      sa_family_t sa_family;  /* Address Family (2 bytes) where sa_family_t is unsigned short integer*/
      char sa_data[14];       /* Address data (14 bytes) */
    };
    ```
    
    **Little Endian 32-bit** (Linux REGISTER LEVEL):
    
    | byte 3            |  byte 2           |  byte 1           |  byte 0           |                               |
    | ----------------- | ----------------- | ----------------- | ----------------- | ----------------------------- |
    |  **sa_data[12]**  |  **sa_data[13]**  | **sa_family[00]** | **sa_family[01]** | ->right shifted onto the wire |
    |  **sa_data[08]**  |  **sa_data[09]**  | **sa_data[10]**   | **sa_data[11]**   | ->right shifted onto the wire |
    |  **sa_data[04]**  |  **sa_data[05]**  | **sa_data[06]**   | **sa_data[07]**   | ->right shifted onto the wire |
    |  **sa_data[00]**  |  **sa_data[01]**  | **sa_data[02]**   | **sa_data[03]**   | ->right shifted onto the wire |
    
    BOOK:
    
    |  byte 0           | byte 1            | byte 2          | byte 3          |
    | ----------------- | ----------------- | --------------- | --------------- |
    | **sa_family[01]** | **sa_family[00]** | **sa_data[13]** | **sa_data[12]** |
    | **sa_data[11]**   | **sa_data[10]**   | **sa_data[09]** | **sa_data[08]** |
    | **sa_data[07]**   | **sa_data[06]**   | **sa_data[05]** | **sa_data[04]** |
    | **sa_data[03]**   | **sa_data[02]**   | **sa_data[01]** | **sa_data[00]** |

    
1. All addresses must define the **sa_family** member in exactly the same location in the structure since **sa_family** determines how the remaining bytes of the address are interpreted.

### Forming Local/UNIX Addresses:
1. **Local Address Format** used by socket local to the host (your PC running Linux).
1. Ex: when a file queued to be printed using the **lpr(1)** command, it uses a **local socket** to communicate with the **spooling service** on your PC instead of using **TCP/IP** for local communication which is less efficient.
1. The **local address family** has been referred to as the **AF_UNIX** domain. These addresses use **local UNIX filenames** to act as the **socket name**.
1. **Linux kernels 2.2.0** and later support **abstract socket names**, which you'll learn about shortly.
1. The **AF_LOCAL** and **AF_UNIX addresses** use **sockaddr_un** structure name defined in **#include <sys/un.h>**
    
    ```
    /*defined in #include <sys/un.h>*/
    struct sockaddr_un {
      sa_family_t sun_family;     /* Address Family (2 bytes) where sa_family_t is 16-bit unsigned short integer*/
      char        sun_path[108];  /* Pathname data (108 bytes)*/
    };
    ```
    
### Forming Traditional Local Addresses:
1. The **Address Name Space** for traditional **Local Addresses** are **file system pathnames**.
1. A **process** might name its local socket by any valid **pathname**. To be valid, however:  
    1. The process naming the socket must have access to all directory components of the pathname and permissions to create the final socket object in the directory named.
    1. Figure 2.2 shows the physical layout of a socket **/dev/printer**, which you may have active on your system. The **lpd** printer daemon listens on this local socket address.

    |  byte 0 (popped first)           |  byte 1                          |  byte 2                          |  byte 3 (popped last)            |
    | -------------------------------- | -------------------------------- | -------------------------------- | -------------------------------- |
    |  **sun_family[01]=AF_LOCAL[1]**  |  **sun_family[00]=AF_LOCAL[0]**  |  **sun_path[107]='/'**           |  **sun_path[106]='d'**           |
    |  **sun_path[105]='e'**           |  **sun_path[104]='v'**           |  **sun_path[103]='/'**           |  **sun_path[102]='p'**           |
    |  **sun_path[101]='r'**           |  **sun_path[100]='i'**           |  **sun_path[99]='n'**            |  **sun_path[98]='t'**            |
    |  **sun_path[97]='e'**            |  **sun_path[96]='r'**            |  **sun_path[95]..**              |  **..sun_path[0]=**              |
    
    |  byte 3 (popped last)  |  byte 2                |  byte 1                         |  byte 0 (popped first)          |
    | ---------------------- | ---------------------- | ------------------------------- | ------------------------------- |
    |  **sun_path[106]='d'** |  **sun_path[107]='/'** |  **sun_family[00]=AF_LOCAL[0]** |  **sun_family[01]=AF_LOCAL[1]** |
    |  **sun_path[102]='p'** |  **sun_path[103]='/'** |  **sun_path[104]='v'**          |  **sun_path[105]='e'**          |
    |  **sun_path[98]='t'**  |  **sun_path[99]='n'**  |  **sun_path[100]='i'**          |  **sun_path[101]='r'**          |
    |  **..sun_path[0]=**    |  **...sun_path[95]=0** |  **sun_path[96]='r'**           |  **sun_path[97]='e'**           |

1. When instantiating the object of the address structure, it's a good idea to completely initialize it to zero:
    
    ```
    struct sockaddr_un uaddr;         /*instantiate uaddr object*/
    memset(&uaddr,0,sizeof(uaddr));   /*initialize each byte of uaddr to 0*/
    ```
    
### Forming Abstract Local Addresses:
1. makes it possible to create an **abstract name** for a **local socket** which does not require a **file system object**.
1. achieved by setting the **first byte** of the **pathname** to a **Null**.
1. the **bytes that follow** the first null in (2) become part of the **abstract name**!
1. **__Caution__**: when using **SUN_LEN()** macro to compute the length of the abstract **AF_LOCAL** or **AF_UNIX socket address**; make sure to do it before the first byte is set to null to make sure the computed length is correct.

### Formatin Internet IPv4 Socket Addresses:
1. The IPv4 Socket requires the **domain** argument to be set to **AF_INET**.
1. **AF_INET** allows the socket to communicate with other hosts over TCP/IP network.
1. requires this header file and this 2 structs:
    
    ```
    #incluse <netinet/in.h>
    ```
    
    
    ```
    struct sockaddr_in 
    {
    sa_family_t sin_family;    /* Address Family (AF_INET in Big Endian Order): byte1 and byte0*/
    uint16_t sin_port;         /* Port Number (Big Endian Order): byte3 and byte02/
    struct in_addr sin_addr;   /* The IP Address (Big Endian Order): byte7 through byte04 */
    unsigned char sin_zero[8]; /* Pad bytes */
    };
    ```
    
    32-bit REGISTER LEVEL (Big Endian Order):
    
    | byte 3           | byte 2           | byte 1            |  byte 0            |                                   |
    | ---------------- | ---------------- | ----------------- | ------------------ | --------------------------------- |
    | **sin_port[0]**  | **sin_port[1]**  | **sin_family[0]** |  **sin_family[1]** | ->1st right shifted onto the wire |
    | **sin_addr[0]**  | **sin_addr[1]**  | **sin_addr[2]**   |  **sin_addr[3]**   | ->2nd right shifted onto the wire |
    | **sin_zero[04]** | **sin_zero[05]** | **sin_zero[06]**  |  **sin_zero[07]**  | ->3rd right shifted onto the wire |
    | **sin_zero[00]** | **sin_zero[01]** | **sin_zero[02]**  |  **sin_zero[03]**  | ->4th right shifted onto the wire |

    
    ```
    struct in_addr 
    {
    uint32_t s_addr; /* The IP Address */
    };
    ```
    
1. Use ip(4) man page to get more info about IPv4 Internet Addresses.

### Understanding Network Byte Order:
1. Different CPU architectures have different arrangements for grouping multiple bytes of data together to form integers (size of integer is the size of the register) of 16, 32, or more bits.
    1. Thus, a CPU with 16-bit architecture will have 16-registers and 16-bit integer.
1. The two most basic byte orderings are:
    1. Big-Endian (MSByte first; Motorola 68000 CPUs use Big-Endian). Ex of a 32-hexidecimal value of **4600** which is **0x1234**

        | 32-bit Register |          |           |              |
        | --------------- | -------- | --------- | ------------ |
        | byte 3 (MSB)    | byte 2   | byte 1    | byte 0 (LSB) |
        | **0x12**        | **0x34** | **0x00**  | **0x00**     |

    1. Little-Endian(LSByte first; Intel CPUs use Little-Endian); Ex of a 32-hexidecimal value of **4600** which is **0x1234**:

        |  byte 3  | byte 2   | byte 1   | byte 0    |
        | -------- | -------- | -------- | --------- |
        | **0x00** | **0x00** | **0x12** | **0x34**  |

1. Networks use Bid-Endian byte order thus each system using Little Endian byte order must convert the received messages to Little-Endian.
1. AF_INET, AF_LOCAL and AF_UNIX are already in Big Endian Order?

### Performing Endian Conversions:
1. The direction of conversions:
    1. Host Ordering (Little Endian on most CPUs) to Network Ordering (Big Endian).
    1. Network Ordering (Big Endian) to Host Ordering (Little Endian on most CPUs). 
1. The categories of conversions:
    1. **Short (16-bit)** integer conversion.
    1. **Long (32-bit)** integer conversion.
        
        ```
        #include <netinet/in.h>
        unsigned long htonl(unsigned long hostlong);    // host to network long (32-bit)
        unsigned short htons(unsigned short hostshort); // host to network short (16-bit)
        unsigned long ntohl(unsigned long netlong);     // network to host long (32-bit)
        unsigned short ntohs(unsigned short netshort);  // network to host short (16-bit)
        ```
        
1. See byteorder(3) man page.

### Unspecified Address Family:
1. **AF_UNSPEC** is the C macro which represents the Unspecified Address Family.
1. **AF_UNSPEC** acts as a safe placeholder until the address family to be used is determined.
1. **AF_UNSPEC** used when writing a program that must work with many different protocols and address families, and you need to be able to specify the Address Family later:
    
    ```
    union {
    sockaddr sa;
    sockaddr_un un;
    sockaddr_in in;
    sockaddr_in6 in6;
    sockaddr_x25 x25;
    full_sockaddr_ax25 ax25;
    sockaddr_atalk at;
    } u;
    
    u.sa.sa_family = AF_UNSPEC;
    #Later in the program, when you go to place an AF_INET address into this union, you would use:
    u.in.sin_family = AF_INET;
    
    ```
    
    ### Compile:
    
    ```
    gcc -c -D_GNU_SOURCE -Wall 02LST01.c
    gcc 02LST01.o -o 02LST01.run
    ./02LST01.run
    ```
    
### 02LST01.c:
1. Code:
    
    ```
    /* af_unix.c:
      * *
      * * AF_UNIX Socket Example:
      * */
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <errno.h>
    #include <string.h>
    #include <sys/types.h>
    #include <sys/stat.h>
    #include <sys/socket.h>
    #include <sys/un.h>
    
    /*
      * * This function reports the error and
      * * exits back to the shell:
      * */
    static void bail(const char *on_what) 
    {
        perror(on_what);
        exit(1);
    }
    
    
    int main(int argc,char **argv,char **envp) 
    {
    
    int z; /* Status return code */
    int sck_unix; /* Socket */
    struct sockaddr_un adr_unix;/* AF_UNIX */
    int len_unix; /* length */
    const char pth_unix[]="/tmp/my_sock";
    
    /*
    * Create a AF_UNIX (aka AF_LOCAL) socket:
    * socket() returns the File Descriptor so sck_unix holds the File Descriptor for the created socket.
    * */
    sck_unix = socket(AF_UNIX,SOCK_STREAM,0);
    printf("File Descriptr sck_unix: %d\n", sck_unix);
    // check to make sure the socket was created
    if ( sck_unix == -1 )
    {
        printf("bailing socket\n");
        bail("socket()");
    }
    
    /*
    * Since AF_UNIX address results in a 
    * file system object being created,
    * the object must be removed when
    * it's no longer required.
    * * Here we remove the pathname for the
    * * socket, in case it existed from a
    * * prior run. Ignore errors (it might
    * * not exist).
    * */
    unlink(pth_unix);
    
    /*
    * * Form an AF_UNIX Address:
    * */
    memset(&adr_unix,0,sizeof(adr_unix));
    
    adr_unix.sun_family = AF_UNIX;
    printf("adr_unix.sun_family: %d\n", AF_UNIX);
    
    printf("path_unix[0-%d]: %s\n",(sizeof(pth_unix)-2), pth_unix);
    printf("pth_unix[12]: %d\n", pth_unix[12]);
    printf("sizeof(path_unix): %d\n", sizeof(pth_unix));
    //copy data from "pth_unix" to "adr_unix.sun_path":
    strncpy(adr_unix.sun_path, pth_unix, sizeof((pth_unix)));
    
    // put a terminating null so SUN_LEN() can be used:
    adr_unix.sun_path[(sizeof(adr_unix.sun_path))] = 0;
    printf("adr_unix.sun_path: %s\n", &(adr_unix.sun_path));
    printf("adr_unix.sun_family: %02x\n", adr_unix.sun_family);
    
    len_unix = SUN_LEN(&adr_unix);
    printf("len_unix: %d\n", len_unix);
    
    // Now bind the address to the socket:
    z = bind(sck_unix,(struct sockaddr *) &adr_unix,len_unix);
    // make sure it bound:
    if ( z == -1 )
    {
        printf("bailing bind() 2");
        bail("bind()");
    }
    
    /*
    * * Display all of our bound sockets:
    * */
    system("netstat -pa --unix 2>/dev/null| "
    "sed -n '/^Active UNIX/,/^Proto/p;"
    "/af_unix/p'");
    system("netstat --unix -p | grep my_sock");
    system("ls -la /tmp/my_sock");
    
    /*
    * * Close and unlink our socket path:
    * */
    close(sck_unix);
    unlink(pth_unix);
    unlink("/tmp/mys");
    
    return 0;
    }
    ```
    
### 02LST02.c:
1. Code:
    
    ```
    /* af_unix.c:
      * *
      * * AF_UNIX Socket Example:
      * */
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <errno.h>
    #include <string.h>
    #include <sys/types.h>
    #include <sys/stat.h>
    #include <sys/socket.h>
    #include <sys/un.h>
    
    /*
      * * This function reports the error and
      * * exits back to the shell:
      * */
    static void bail(const char *on_what) 
    {
        perror(on_what);
        exit(1);
    }
    
    void bytes(unsigned char * address,int num)
    {
        int n=num, i =0;
        unsigned char* byte_array = address;
        while (i < n)
        {
                printf("\|%d: \|\t",i);
                printf("\|%02X \|\t",(unsigned)byte_array[i]);
                printf("\|%c \|\t",(unsigned)byte_array[i]);
                printf("\|%d\n",(unsigned)byte_array[i]);
            i++;
        }
    }
    
    int main(int argc,char **argv,char **envp) 
    {
        
        int z; /* Status return code */
        int sck_unix; /* Socket */
        struct sockaddr_un adr_unix;/* AF_UNIX */
        int len_unix; /* length */
        const char pth_unix[]="Z*MY-SOCKET"; //Here Z character is just a placeholder and later replaced by a NULL byte.
        
        /*
        * Create a AF_UNIX (aka AF_LOCAL) socket:
        * socket() returns the File Descriptor so sck_unix holds the File Descriptor for the created socket.
        * */
        sck_unix = socket(AF_UNIX,SOCK_STREAM,0);
        printf("File Descriptr sck_unix: %d\n", sck_unix);
        // check to make sure the socket was created
        if ( sck_unix == -1 )
        {
            printf("bailing socket\n");
            bail("socket()");
        }
        
        /*
        * Since AF_UNIX address results in a 
        * file system object being created,
        * the object must be removed when
        * it's no longer required.
        * * Here we remove the pathname for the
        * * socket, in case it existed from a
        * * prior run. Ignore errors (it might
        * * not exist).
        * */
        unlink(pth_unix);
        
        /*
        * * Form an AF_UNIX Address:
        * */
        memset(&adr_unix,0,sizeof(adr_unix));
        
        adr_unix.sun_family = AF_UNIX;
        printf("adr_unix.sun_family: %d\n", AF_UNIX);
        
        printf("pth_unix[0-%d]: %s\n",(sizeof(pth_unix)-2), pth_unix);
        bytes(&pth_unix,12);
        
        //copy data from "pth_unix" to "adr_unix.sun_path":
        strncpy(adr_unix.sun_path, pth_unix, sizeof((pth_unix)));
        
        // put a terminating null so SUN_LEN() can be used:
        adr_unix.sun_path[(strlen(adr_unix.sun_path))] = 0;
        printf("adr_unix.sun_path[0-%d]:\n", (strlen(adr_unix.sun_path)) );
        bytes(&adr_unix.sun_path,12);
        
        printf("adr_unix.sun_family: %02x\n", adr_unix.sun_family);
        
        len_unix = SUN_LEN(&adr_unix);
        printf("len_unix: %d\n", len_unix);
        
        // set the 0 byte to Null as per Abstract Local Address requirements
        // Make sure to use SUN_LEN() before setting this byte to Null!!!!:
        adr_unix.sun_path[0]=0;
        
        // Now bind the address to the socket:
        z = bind(sck_unix,(struct sockaddr *) &adr_unix,len_unix);
        // make sure it bound:
        if ( z == -1 )
        {
            printf("bailing bind() 2");
            bail("bind()");
        }
        
        /*
        * * Display all of our bound sockets:
        * */
        system("netstat -pa --unix 2>/dev/null| "
        "sed -n '/^Active UNIX/,/^Proto/p;"
        "/af_unix/p'");
        system("netstat --unix -p | grep 02LST02");
        //	system("ls -la /tmp/my_sock");
        
        /*
        * * Close and unlink our socket path:
        * */
        close(sck_unix);
        unlink(pth_unix);
        unlink("/tmp/mys");
      
    return 0;
    }
    ```
    