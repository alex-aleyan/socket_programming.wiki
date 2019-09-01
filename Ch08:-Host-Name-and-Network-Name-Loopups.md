### Files used to resolve hostname into an IP address:====
* To resolve a hostname to an IP address, the system must be properly configured.
* This files are used as intermediates between your application and the services responsible for hostname to ip address resolution:
    
    ```
    /etc/resolv.conf
    /etc/hosts
    /etc/nsswitch.conf
    ```
    
### ex01 uname(), gethostname() and getdomainname():======
* ```uname(struct utsname *buf)```
  * tells your program a little bit about the system in which it is executing.
  * ```struct utsname *buf``` accepts information from the function about the system!
  * ```return value``` is zero when successful, or −1 when an error is reported (errno will contain the reason for the error).
  * returns information into the ```structure buf``` argument!
      
      ```
      #include <sys/utsname.h>
      
      int uname(struct utsname *buf);
      ```
      
* ```gethostname(char *name, size_t len)```
  * used to determine your systems hostname.
  * ```char *name``` is the receiving buffer, which must be **len** bytes in length or longer.
  * ```size_t len``` the maximum length of the receiving buffer name in bytes. Must include:
    * the total length of the hostname to be returned 
    * and the terminating **null byte**.
  * ```return value``` is zero if successful, or −1 if an error occured (described by the external variable errno).
      
      ```
      #include <unistd.h>
      
      int gethostname(char *name, size_t len);
      ```
      
* ```getdomainname(char *name, size_t len)```
  * used to inquire about the host's NIS domain name (using the ```uname()``` function)
  * identical in use to **gethostname()** func. The 2 arguments are:
    * ```char *name``` the buffer name, which is to receive the domain name and is at least len bytes in length.
    * ```size_t len``` the buffer length (len), in bytes, of the buffer name.
    * the **return** value is zero when successful, or **-1** when an error occured. Consult the **errno** for the error code.
    
    ```
    #include <unistd.h>
      
    int getdomainname(char *name,size_t len);
    ```
    
### Resolving Remote Addresses:======
* The functions further described report their errors to ```h_errno```.
  * ```h_errno``` is not thread save: the value suffers the flaw of not being shared between different threads in the same process while the newer **glibc** library has made ```errno``` thread save!
  * ```h_errno``` has this synopsis:
    
    ```  
    #include <netdb.h>
      
    extern int h_errno;
    ```
    
* The C macros used for the h_errno variable are next:
  * **HOST_NOT_FOUND** The specified hostname is unknown.
  * **NO_ADDRESS** The specified hostname is valid, but does not have an IP address.
  * **NO_DATA** Same as NO_ADDRESS.
  * **NO_RECOVERY** A non-recoverable name server error occurred.
  * **TRY_AGAIN** A temporary error occurred on the authoritative name server. Try this operation again later.
* These function use the value of ```h_errno```:
  * ```void herror(const char *msg)``` similar to **perror()** and now considered obsolete. Prints the message ```msg``` and follows the message by the text of the error to **stderr** stream.
  * ```const char * hstrerror(int err)``` accepts the input ```h_errno``` and returns a pointer to a text message describing the error (the pointer is valid until the next call of the function).
* ```struct hostent * gethostbyname(const char *name);```
  * The most important function here!
    
    ```
    #include <netdb.h>
    extern int h_errno;
    struct hostent *gethostbyname(const char *name);
    ```
    
    * ```const char *name``` the name of the host that you want to resolve passes as a C String.
    * ```struct hostent``` the returned pointer to the structure identifies the host in various ways:
        
        ```
        struct hostent {
          char *h_name;       /* official name of host a.k.a. the canonical name*/
          char **h_aliases;   /* alias list; the end of list is the NULL Pointer*/
          int h_addrtype;     /* host address type currently AF_INET for IPv4; will be AF_INET6 once AF_INET6 is fully implemented*/
          int h_length;       /* length of address IP address; 4 for IPv4 and 16 for IPv6 */
          char **h_addr_list; /* an array of pointers where each pointer points to a 4-byte IP addresses */
        };
        
        /* for backward compatibility */
        #define h_addr h_addr_list[0]
        ```
        
    * **char %%**%%h_aliases**
        
        ```
        struct hostent *ptr;
        int x;
          
        ptr = gethostbyname("www.lwn.net");
        for ( x=0; ptr->h_aliases[x] != NULL; ++x ) printf("alias = '%s'\n", ptr->h_aliases[x]);
        ```
        
* ```struct hostent * gethostbyaddr(const char *addr, int len, int type);```
  * reports the hostname based on IP Address.
  * ```const char *addr``` for IPv4, it's the pointer to the sin_addr member of the address structure. Has to be casted to (char *) to satisfy the compiler.
  * ```int len``` is 4 for IPv4 and 16 for IPv6
  * ```int type``` AF_INET for IPv4, AF_INET6 for IPv6.

* ```void sethostent(int stayopen);```
  * used to control how name server queries are performed. Can be used to improve the overall network performance of your application.
  * ```int stayopen```
    * when **TRUE**, the name server queries are performed using TCP/IP socket which remain open with the name server. Useful when your application will make frequent name server requests (the higher-performance option for many queries. 
    * when **FALSE**, the name server queries are performed using UDP/IP datagramp when required. If your application only performs one query at startup, then the FALSE setting is more appropriate.
        
        ```
        #include <netdb.h>
        void sethostent(int stayopen);
        ```
        
* ```void endhostent(void);```
  * a method to end the connection to the name server, thus freeing the TCP/IP socket that is currently in use; important for servers to close file descriptors (and sockets) when they are no longer required.
      
      ```
      #include <netdb.h>
      void endhostent(void);
      ```
      
### README.txt:====
    
    see:
    /etc/resolv.conf
    /etc/hosts
    /etc/nsswitch.conf
    
### makefile:====
    
    #use this compiler:
    CC=gcc
    CC_OPTIONS=-v -Wall -W -D_GNU_SOURCE -W -DGETPROTOBYNUMBER #GETPROTOENT # -DGETSERVBYNAME -DGETSERVBYPORT
    CC_DEBUG_OPTIONS=-v -g --save-temps -Wall -W -D_GNU_SOURCE -W -DGETPROTOBYNUMBER #GETPROTOENT # -DGETSERVBYNAME -DGETSERVBYPORT
    TARGET=printUname.run
    TOP_SRC=printUname.c
    
    #Create macro for header files' incude directory
    H_INCLUDES=./../../include
    #Implements next wildcard: ./mylib/includes/h_files/*c
    H_SOURCE=$(wildcard $(H_INCLUDES)/*.h)
    
    all: clean
      $(CC) $(CC_OPTIONS) -I$(H_INCLUDES) $(TOP_SRC) -o $(TARGET)
    
    #In bash shell, make sure to: "ulimit -c unlimited"
    debug:
      $(CC) $(CC_DEBUG_OPTIONS) -I$(H_INCLUDES) $(TOP_SRC) -o $(TARGET)
    
    
    clean : 
      rm -f *.run *.i *.o *.s
      rm -f core.*
    
### printUname.c====
    
    #include <netdb.h>
    
    #include <stdio.h>
    #include <unistd.h>
    #include <stdlib.h>
    #include <errno.h>
    #include <string.h>
    #include <netdb.h>
    #include <netinet/in.h>
    #include <func.h>
    
    #ifdef ALL
    GETSERVENT
    GETSERVBYNAME
    GETSERVBYPORT
    GETPROTOENT
    GETPROTOBYNUMBER
    #endif
    
    int main()
    {
      printUname();
      printNames();
      printHostByName("box01");
    
      return 0;
    }
    
### func.h====
    
    // SEE CHAPTER 7
    #include <sys/utsname.h>
    
    int printUname(void) {
      int z;
      struct utsname u_name;
    /*
    * #include <sys/utsname.h> /* defines the following structure */
    * struct utsname {
    *  char sysname[SYS_NMLN];    the operating system being used. For Linux is the C string "Linux".
    *  char nodename[SYS_NMLN];   the machine's network node hostname.
    *  char release[SYS_NMLN];    the kernel release Ex: 2.2.10.
    *  char version[SYS_NMLN];    the OS version (version number, date, and time stamp of the kernel build).
    *  char machine[SYS_NMLN];    the hardware type of the host. For example, "i686" represents a Pentium CPU.
    *  char domainname[SYS_NMLN]; the NIS/YP domain name for the host. string (empty for servers not using NIS)
    * };
    */
      
      z = uname(&u_name);
      
      if ( z == -1 ) { 
        fprintf(stderr,"%s: uname(2)\n",
        strerror(errno));
        exit(1);}
      
      printf(" sysname[] = '%s';\n", u_name.sysname);
      printf(" nodename[] = '%s';\n",u_name.nodename);
      printf(" release[] = '%s';\n",  u_name.release);
      printf(" version[] = '%s';\n",  u_name.version);
      printf(" machine[] = '%s';\n",  u_name.machine);
      //printf("domainname[] = '%s';\n",  u_name.__domainname);
      
      return 0;
    }
    
    int printNames(void) {
        int succ_or_fail;
        char buff[32];
    
        succ_or_fail = gethostname(buff, sizeof(buff));
        printf("hostname = '%s'\n", buff);
        succ_or_fail = getdomainname(buff, sizeof(buff));
        printf("domainname = '%s'\n", buff);
    
        return 0;
    }
    
    #include <netdb.h>
    #include <stdio.h>
    #include <stdlib.h>
    
    int printHostByName(char *hostName){
        unsigned int x, x2, i;
        /* struct hostent {
          *   char *h_name;            // official name of host 
        *   char **h_aliases;      // alias list 
        *   int h_addrtype;          // host address type 
        *   int h_length;              // length of address 
        *   char **h_addr_list; // list of pointers pointing to addresses in big endian
        * };
        * // for backward compatibility 
        * #define h_addr h_addr_list[0] */
        struct hostent *hp;
    
        hp = gethostbyname(hostName);
        if ( !hp){
            fprintf(stderr, "%s: host '%s'\n", hstrerror(h_errno), hostName); 
        }   
    
        printf("  Host: %s \n", hostName);
        printf("  Officially: \t%s\n", hp->h_name);
        fputs("  Aliases:\t", stdout);
        for (x2=0; hp->h_aliases[x2]; ++x2){
            if (x2){
                fputs(", ", stdout);
                fputs(hp->h_aliases[x2], stdout);
            }
        }
    
        fputc('\n', stdout);
        printf("  Type: \t\t%s\n", hp->h_addrtype == AF_INET ? "AF_INET" : "AF_INET6");
    
        if ( hp->h_addrtype == AF_INET ) {
    
    //        for (i = 0; hp->h_addr_list[i] != NULL; i++){
            for (i = 0; ((*hp).h_addr_list + i) != NULL; i++){
    
    //            printf("  IP Address: %s \n", inet_ntoa(*(struct in_addr*)(hp->h_addr_list[i])) );
    
                // (*hp).h_addr_list is an array of pointers where 
                // (*hp).h_addr_list points to the address of the first string containing an IP addres
                // ( (*hp).h_addr_list + 1 ) points to the address of the second string containing an IP addres
                // (* ( (*hp).h_addr_list + 1 ) ) returns the string the pointer above point to by deferencing the pointer!
                printf("  IP Address: %s \n", inet_ntoa( *((struct in_addr *) *((*hp).h_addr_list + i) ) ));
            }
            putchar('\n');
        }
    
        return 0;
    
    }
    
### ex02 gethostbyadd_streamServer:======

### REAME.txt====
    
    to run ex01 do: 
    1. 
      ./streamServer.run &
      telnet 127.0.0.1 9099
    
      ./streamServer.run '*' &
      telnet 192.168.40.14 9099
      telnet localhost 9099
    
      ./streamServer.run 192.168.40.14 &
      telnet 192.168.40.14 9099
    
    
    ./streamServer.run 127.0.01 9099
    
### makefile====
    
    #use this compiler:
    CC=gcc
    CC_OPTIONS=-v -Wall -W 
    SERVER_TARGET=streamServer.run
    SERVER_SRC=streamServer.c
    CLIENT_TARGET=streamClient.run
    CLIENT_SRC=streamClient.c
    
    
    # Create macro for header files' incude directory
    #H_INCLUDES=./../../include
    # Implements next wildcard: ./mylib/includes/h_files/*c
    #H_SOURCE=$(wildcard $(H_INCLUDES)/*.h)
    # Alternatively, use C_INCLUDE_PATH and CPLUS_INCLUDE_PATH in bashrc!
    
    all: server client
    
    server:
      #$(CC) $(CC_OPTIONS) -I$(H_INCLUDES) $(SERVER_SRC) -o $(SERVER_TARGET)
      $(CC) $(CC_OPTIONS) $(SERVER_SRC) -o $(SERVER_TARGET)
    
    client:
      #$(CC) $(CC_OPTIONS) -I$(H_INCLUDES) $(CLIENT_SRC) -o $(CLIENT_TARGET)
      $(CC) $(CC_OPTIONS) $(CLIENT_SRC) -o $(CLIENT_TARGET)
    
    clean : 
      rm -f *.run *.log
    
### streamServer.c ====
    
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
        int ipLength;					// Length of IP address (4 bytes X.X.X.X)
        int listen_sock;		// Server's Listening Socket
        int conn_sock;				// Server to Client Connect Socket
        int num_of_bytes; // Number of bytes sent from Server to Client
        time_t time_date; // Current time and date
        char dtbuf[128];		// DateTime info
    
        struct hostent *hostEntry_ptr; // host entry pointer
    
        FILE *logf;
        char fileName[80];
        char readMode[3]="r";
        char writeMode[3]="w";
        char appendMode[3]="a";
    
        strcpy(fileName, argv[0]);
      strcat(fileName,".log");
    
        if ( (logf = fopen( fileName, readMode )) == NULL ){	// if file does not exist
            printf("No file exists. Creating new file\n");
            (logf = fopen( fileName, appendMode)); //writeMode ));		// then we create the file
    
            if (logf == NULL){ // and if we fail to create the file, return a null pointer.
                fprintf(stderr,"Error occurred when IF, exiting");
                fclose(logf);
                return 0; } }
        else { // else file already exists, open it in append mode so we don't delete old log stuff
            printf("File already exists; the log data will be appended to data contained.\n");
            fclose(logf);
            (logf = fopen( fileName, appendMode ));//appendMode ));
    
            if (logf == NULL) {
                fprintf(stderr,"Error occurred when ELSE, exiting");
                fclose(logf);
                return 0;} 
        }
        
        if (argc >= 2)	srvr_addr = argv[1];	// cli provides address
        if (argc >= 3)	srvr_port = argv[2]; // if port provided as 2nd arg via cli
    
      // 1. Create a Listening Socket:
        listen_sock = socket(PF_INET, SOCK_STREAM, 0);
        if (listen_sock == -1) bail("bailing at socket() on line __LINE__");
    
      // 2. Create a Listen Server Socket Address:
        memset(&adr_srvr, 0, sizeof(adr_srvr) );
      adr_srvr.sin_family = AF_INET;
        adr_srvr.sin_port = htons(atoi(srvr_port));
      if (strcmp(srvr_addr, "*") != 0){ //
            adr_srvr.sin_addr.s_addr = inet_addr(srvr_addr);
            if (adr_srvr.sin_addr.s_addr == INADDR_NONE ) bail("bad address."); }
        else	adr_srvr.sin_addr.s_addr = INADDR_ANY; // Wild Address; bind to any address
    
      // 3. Bind the Server Address to the socket:
        ipLength = sizeof(adr_srvr);
        succ_or_fail = bind(listen_sock, (struct sockaddr * ) &adr_srvr, ipLength);
        if ( succ_or_fail  == -1 ) bail("bailing at bind() on line __LINE__");
    
      // 4. Listen to the Clients:
        succ_or_fail = listen(listen_sock, 10);
        if ( succ_or_fail  == -1 ) bail("bailing at listen() on line __LINE__");
    
        //The Server Loop starts here:
        for (;;){
            ipLength = sizeof(adr_clnt);
    //				printf("listen_sock: %d\n", listen_sock);
    //				printBytes(&adr_clnt, 16);
    //				printf("&ipLength: %d\n", ipLength);
            // 5. Accept incomming connection from the clients and create a Connection Socket per each Client Accept:
            conn_sock = accept(listen_sock, (struct sockaddr *) &adr_clnt, &ipLength);
            if ( conn_sock == -1) bail("bailing at accept() on line __LINE__");
    
            fprintf(logf, "Client %s:", inet_ntoa(adr_clnt.sin_addr));
    
            hostEntry_ptr = gethostbyaddr( (char *) &adr_clnt.sin_addr, sizeof(adr_clnt.sin_addr), adr_clnt.sin_family);
            if ( hostEntry_ptr == NULL)	fprintf(logf, "Error: %s\n", hstrerror(h_errno));
            else	fprintf(logf, " %s\n", (*hostEntry_ptr).h_name);
            //else	fprintf(stdout, " %s\n", (*hostEntry_ptr).h_name);
            printf(" %s\n", (*hostEntry_ptr).h_name);
    
            fflush(logf);
    
            //Generate a time stamp:
            time(&time_date);
            num_of_bytes = (int) strftime(dtbuf, sizeof(dtbuf),"%A %b %d %H:%M:%S %Y\n", localtime(&time_date));
    
            succ_or_fail = write(conn_sock, dtbuf, num_of_bytes);
            if ( succ_or_fail == -1) bail("bailing at write() on line __LINE__");
    
            close(conn_sock);
        } 
    fclose(logf);
    }
    