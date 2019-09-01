====Connection Steps:====

^  ^  Client  ^  Server  ^ 
|  1  |  Create a socket using **socket()** func  |  Create a socket using **socket()** func  |
|  2  |  Optionally bind a socket  |  Bind a socket Address using **bind()** func  |
|  3  |    |  Listen for a connect using **listen()** func  |
|  4  |  Connect to a remote socket using **connect()** func  |  Accept a connection using **accept()** func  |
|  5  |  Communicate using **read()** and **write()** funcs  |  Communicate using **read()** and **write()** funcs  |
|  6  |  Close the socket using **close()** func  |  Close the accepted socket using **close()** func and **accept()** another connection from **listen()** socket  |

====There are 2 types of sockets:====
  * **Listening Socket**: the sockets that are being used for listening (passed to the **listen()** function call at one point). __No reading or writing of data__ to these sockets is permitted.
  * **Connected Socket**: Sockets that have been returned by **accept()**. These are connected to a client process, and can be __used to read and write data__.
====listen():====
  * used by the server to listen for incoming connections
  * the functions accepts 2 arguments:
    * ''int s'' is the socket to use as the listening socket.
    * ''int backlog'' specifies the connect queue length in the number of entries.
<code>
#include <sys/socket.h>

int listen(int s,int backlog);
</code>

====Connect Queue:====
  * The **listen()** function takes the **int blacklog** as the second argument, but what does the backlog specify?
  * The backlog argument specifies the **connect queue** length in a number of entries.
  * Every time a client attempts to connect to a server, the **connect request** takes place at the kernel level of the server (managed by listen() command). The kernel puts the request onto the **connect queue** (a fifo of Client Requests to a server within the kernel). The accept() command is then used to pop these connections off the **connect queue** for the server code to process!
  * **Client Connects -> KERNEL -> listen places conncetion onto the connect queue -> accept() pops the connection from the queue for the server code to process it**.
  * The backlog value corresponds to the connections that have been established (placed onto the queue) but still waiting to be accepted by the server.
  * Never set blacklog value to 0 (use 16 or more for busy servers):
    * if the server accepts one connection and then completely processes this request before accepting the next connection, use a larger backlog value. The longer each request takes to process, the more critical the backlog queue length becomes.
    * If the server can concurrently process several client connections, the backlog
parameter value can be lower. The server will loop back and accept the next pending connect, within the limits of a very efficient processing loop.
====accept():====
  * 
  * the functions takes 3 arguments:
    * int s is the listening socket which is listening for connections
    * struct sockaddr *addr is the pointer to a socket address structure which receives the client socket address.
    * int *addrlen is the maximum length of the receiving socket address buffer addr. It's both input and output:
      * upon input, it specifies the maximum lendth of addr. Cautions, always initialize this value with the maximum lendth of the address prior to calling **accept()** function.
      * after function is called, it contains the actual length of the address that was returned.
    * 


<code>
#include <sys/types.h>
#include <sys/socket.h>

int accept(int s, struct sockaddr *addr, int *addrlen);
</code>
====README:====
<code>
to run ex01 do: 

./streamServer.run 127.0.01 9099
./streamClient.run 127.0.0.1 9099

sudo watch "netstat -neopa | grep 'stream\|Recv-Q'"
</code>


====makefile:====
<code>
#use this compiler:
CC=gcc
CC_OPTIONS=-v -Wall -W -D_GNU_SOURCE
CC_DEBUG_OPTIONS=-v -g --save-temps -Wall -W -D_GNU_SOURCE -W -DGETPROTOBYNUMBER
SERVER_TARGET=streamServer.run
SERVER_SRC=streamServer.c
CLIENT_TARGET=streamClient.run
CLIENT_SRC=streamClient.c

#Create macro for header files' incude directory
#H_INCLUDES=./../../include
#Implements next wildcard: ./mylib/includes/h_files/*c
#H_SOURCE=$(wildcard $(H_INCLUDES)/*.h)


all: server client


debug_server:
	$(CC) $(CC_DEBUG_OPTIONS) $(SERVER_SRC) -o $(SERVER_TARGET)

debug_client:
	$(CC) $(CC_DEBUG_OPTIONS) $(CLIENT_SRC) -o $(CLIENT_TARGET)


server:
	$(CC) $(CC_OPTIONS) $(SERVER_SRC) -o $(SERVER_TARGET)

client:
	$(CC) $(CC_OPTIONS) $(CLIENT_SRC) -o $(CLIENT_TARGET)
  

clean : 
#rm -f $(SERVER_TARGET) $(CLIENT_TARGET)
	rm -f *.run *.i *.o *.s *.core
</code>

====streamClient.c:====
<code>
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
		int len_of_IP_addr;										// Length of the IP Address (127.0.0.1 yields 4 bytes)
		int client_sock_fd;										//The file descriptor to the socket created using socket() function: 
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
		system("sleep 3");

  // Close the connection
		close(client_sock_fd);

		putchar('\n');

		return 0;
}
</code>

====streamServer.c:====
<code>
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

		succ_or_fail = listen(listen_sock, 10); // backlog set to 10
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
</code>