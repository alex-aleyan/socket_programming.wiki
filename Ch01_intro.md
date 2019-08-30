## Chapter 1

### History:
1. **ARPA**: **A**dvanced **R**esearch **P**rojects **A**gency. 
1. **DARPA**: **Defence** **A**dvanced **R**esearch **P**rojects **A**gency. 
1. **UCB**: **U**niversity of **C**alifornia, **B**erkeley. 
1. **BSD UNIX** is the flavor of UNIX system developed by **UCB**. 

### Sockets:
1. A **socket = a telephone**. 
1. Sockets represent endpoints in a line of communication. 
1. In between the endpoints exists the data communications network. 
1. Sockets have **network addresses + port** = **country code + telephone numbers**. 
1. By indicating the address of the **remote socket**, your program can establish a line of communication between your **local socket** and that **remote endpoint**. 
1. Socket addresses are discussed in **Chapter 2, "Domains and Address Families."** 

### Using Sockets:
1. Notation **man prog_name(2)** means look in **section 2** of **prog_name manual**. 
1. Sockets can be used for **stdin(file unit 0), stdout(file unit 1), stderr(file unit 2)**. 
1. **File Descriptor** a.k.a. **File Unit Number** or **QDisk**: Sockets are referenced by **File Unit Numbers** in the same way that opened files are. These **Unit Numbers** share the same **"Number Space"**—for example, you cannot have both a **socket** with **unit number 4** and an open **file** on **unit number 4** at the same time. 
1. Some **differences between sockets** and opened **files**: 
    1. You cannot **lseek(2)** on a **socket** (this restriction also applies to **pipes**). 
    1. **Sockets** can have **network addresses** associated with them. **Files** and **pipes** do not have **network addresses**. 
    1. **Sockets** have different **option capabilities** that can be **queried** and **set** using **ioctl(2)**. 
    1. **Sockets** must be in the correct **state** to perform **input or output**. Conversely, **opened disk files** can be **read** from or **written** to at any time. 

### Referencing Sockets:
1. When  a new file is opened using the **open(2)** function call, the next available and lowest **File Descriptor** (a.k.a **file unit numbers**) is returned by the **Linux kernel**. 
1. The **file unit numbers** can also refer to specific **sockets** and can take on **zero** or **positive values**. 
1. This **"handle"** (**File Descriptor**) is used in all other functions that operate upon opened files. 
1. **File Descriptor** can refer to an **opened network socket** or to an **opened file**. 
1. Linux kernel makes no distinction between **files** and **sockets** when allocating **unit numbers**. 
1. Functions like **read(2)** and **write(2)** can operate upon both **open files** and **opened sockets**. 


### int pipe(int fd[2]); #<unistd.h>
1. creates a line of communication in one direction only from fd[0] to fd[1] 
1. fd[0] contains the file descriptor number for the read end of the pipe. 
1. fd[1] receives the file descriptor number for the write end of the pipe. 

### int socketpair(int domain, int type, int protocol, int* fd[2]); #<socket.h> <types.h>
1. Sockets allow processes to communicate in both directions (bidirectional) while pipe are unidirectional only. 
1. **Domain (a.k.a. Address Family)**: **Local Domain** sockets only (**AF_LOCAL, AF_UNIX**; Chapter 2) 
1. **Type**: Type of a Socket to create (**SOCK_STREAM, SOCK_DGRAM**; Chapter 4). 
1. **Protocol**: protocol to be used (set to 0; automatic). 
1. ***fd pointer** to the array that will receive the file descriptors that reference the created sockets. 

### ssize_t write(int fd, void *buf, size_t count);
1. write data to the **file descriptor fd**. 
1. **fd** specifies the **File Descriptor** to read from. 
1. ***buf** specifies the buffer containing the data to be copied to the **File Descriptor's buffer**. 
1. **count** specifies the ***buf buffer size** so write() does not read past *buf. 

### ssize_t read(int fd, void *buf, size_t count);
1. puts the content of the File Descriptor's **buffer** into the supplied buffer. 
1. **fd** specifies the **File Descriptor** to read from. 
1. ***buf** specifies the **buffer** where the content read from the **File Descriptor** will be copied to. 
1. **count** specifies the ***buf** buffer size so **read()** does not write past ***buf**. 

### char strerror(int errnum);
1. Exaple:
    
    ```
    strerror(errno)
    ```
    
1. return value is zero if successful, -1 otherwise. The **errno** should be consulted for specific reason (errno always contains posted errors). 

### system();
1. Example:
    
    ```
    system("netstat --unix -p");
    system("lsof -i tcp");
    ```
    
### int shutdown(int s, int how);
1. **s** is the **socket descriptor** to be partially shutdown. 
1. **how**  is an **enum** value which indicates how this socket to be shutdown. 
  * **SHUT_RD** no further reads allowed on the socket, 
  * **SHUT_WR** no further writes allowed on the socket, 
  * **SHUT_RDWR** no further reads/writes allowed on the socket)
1. **return value** is **0** if successful, otherwise **-1**. 
1. Shutting down the writing end of a socket solves a number of thorny problems: 
    1. Flushes out the **kernel buffers** (**QDisk**???) that contain any pending data to be sent. Data is buffered by the kernel networking software to improve performance. 
    1. Sends an **EOF** indication to the **remote socket**; tells the remote reading process that no more data is sent on this socket.  
    1. Leaves the partially shutdown socket open for reading. This makes it possible to receive confirmation messages after the **EOF** indication has been sent on the socket.  
    1. Disregards the number of open references on the socket. Only the last **close(2)** on a socket will cause an **end-of-file** indication to be sent.  
1. __Solves the problem of **close()** func called on a socket with duplicated **File Descriptors**__.  
1. Causes the **pending read data** and **newly sent data** to be silently ignored. Reading from closed socket will return an error.  
1. **Typical Errors** returned by **shutdown()**: 
    1. **EBADF** socket is not a valid file descriptor. 
    1. **ENOTSOCK** file descriptor is not a socket. 
    1. **ENOTCONN** socket is not connected. 
1. The **shutdown()** function does not release the socket's **File Descriptor** so **close()** function must be called to release it. 

### int fd_dup dup(int fd);
1. Example:
    
    ```
    int *s; /* Existing socket */
    int *d; /* Duplicated socket */
    d = dup(s); /* duplicate this socket */
    close(s); /* nothing happens yet; order d.n. matter even if it was d instead of s still nothing happens */
    close(d); /* last close, so shutdown socket */
    ```
      
1. If a **socket's file descriptor** is duplicated using **dup(2)** or a **dup2(2)**, only the last outstanding **close(2)** call  closes down the socket. 
2. This happens because the other **duplicated file descriptors** are still considered to be in use.  
3. closing the last surviving **file descriptor** for that socket would close the socket. 
4. The problem above (aslo applied to forked processes) can be solved using **shutdown()**:
    1. Code:
        
        ```
        int s; /* Existing socket */
        int d; /* Duplicated socket */
        d = dup(s); /* duplicate this socket */
        shutdown(s,SHUT_RDWR); /* immediate shutdown */
        ```
        
    1. Compile:
        
        ```
        gcc -c -D_GNU_SOURCE -Wall 01LST02.c 
        gcc 01LST02.o -o 01LST02.run 
        see /usr/include and /usr/include/sys
        ```
        
### 01LST01.c:
    
  ```
  #include <stdio.h>
  #include <stdlib.h>
  #include <unistd.h>
  #include <errno.h>
  #include <string.h>
  #include <sys/types.h>
  #include <sys/socket.h>
  
  int main (int argc, char ** argv) 
  {
    int z;    //return status
    int s[2]; //pair of local sockets
    
    // create a pair of local sockets
    z = socketpair(AF_LOCAL,SOCK_STREAM,0,s);
  
    if (z == -1)
    {
      fprintf(stderr, "%s: socketpair (AF_LOCAL,SOCK_STREAM,0)\n", strerror(errno));
      return 1; //failed
    }
    
    printf("s[0]=%d\n", s[0]);
    printf("s[1]=%d\n",s[1]);
  
    system("netstat --unix -p");
    system("lsof -i tcp");
    return 0;
  
  }  
  ```
  

### 01LST02.c:

  
  ```
  /* Listing 1.2:
  * *
  * * Example performing I/O on a Socket Pair:
  * */
  
  // see /usr/include:
  #include <stdio.h>
  #include <unistd.h>
  #include <stdlib.h>
  #include <errno.h>
  #include <string.h>
  #include <sys/types.h>
  #include <sys/socket.h>
  
  int main(int argc,char **argv) 
  {
  
  int z;			/* Status return value */
  int s[2];		/* Pair of sockets */
  //char *cp;		/* A work pointer */
  char readBuffer[80];	/* Work readBufferfer */
  char writeBuffer[80];	/* Work readBufferfer */
  
  
  
  // CREATE A SOCKET:
  //z=0 if socketpair() successful, else -1
  // socketpair(int domain, int type, int protocol, int fds[2])
  z = socketpair(AF_LOCAL,SOCK_STREAM,0,s);
  
  if ( z == -1 ) {
  fprintf(stderr, "%s: socketpair(AF_LOCAL,SOCK_STREAM," "0)\n",
  strerror(errno));
  return 1; /* Failed */
  }
  
  
  
  // WRITE A MESSAGE TO SOCKER s[1]:
  //     write(writeToFileDescriptor,pointerToBuffer,sizeOfMessage)
  strcpy(writeBuffer,"Hello!");
  z = write(s[1],writeBuffer,strlen(writeBuffer));
  
  if ( z < 0 ) 
  {
    fprintf(stderr,"%s: write(%d,\"%s\",%d)\n", strerror(errno),s[1],writeBuffer, (int) strlen(writeBuffer) );
    //fprintf(stderr,"%s: write(%d", strerror(errno),s[1]);
    //fprintf(stderr,"\"%s\",%d)\n", writeBuffer, (int) strlen(writeBuffer) );
    
    return 2; /* Failed write */
  }
  
  printf("Wrote message '%s' on s[2]\n",writeBuffer);
  
  
  
  //READ FROM SOCKET  s[0]:
  //read(readFromFileDescriptor,readBufferf, sizeOfBuf)
  z = read(s[0],readBuffer,sizeof(readBuffer));
  
  if ( z < 0 ) 
  {
    fprintf(stderr,
    "%s: read(%d,readBuffer,%d)\n", (int) strerror(errno),s[0],sizeof(readBuffer));
    return 3; /* Failed read */
  }
  
  // Report received message:
  readBuffer[z] = 0; /*set NUL terminate so printf d.n. read past readBuffer[z-1] element*/
  printf("Received message '%s' from socket s[0]\n", readBuffer);
  
  
  
  // SEND REPLY BACK TO s[1] FROM s[0]
  strcpy(writeBuffer,"Go Away!");
  z = write(s[0],writeBuffer, strlen(writeBuffer));
  
  if ( z < 0 ) 
  {
    fprintf(stderr,"%s: write(%d,\"%s\",%d)\n",(int) strerror(errno),s[0],writeBuffer,strlen(writeBuffer));
    return 4; /* Failed write */
  }
  
  printf("Wrote message '%s' on s[0]\n",writeBuffer);
  
  
  
  //READ FROM SOCKET s[1]:
  // return value is the number of bytes read, if zero, then EOF was encountered right away (0 bytes read)
  z = read(s[1],readBuffer,sizeof(readBuffer));
  
  if ( z < 0 ) 
  {
    fprintf(stderr, "%s: read(%d,readBuffer,%d)\n", strerror(errno), s[1], sizeof(readBuffer));
    return 3; /* Failed read */
  }
  
  //Report message received by s[0]:
  readBuffer[z] = 0; /*set NUL terminate so printf d.n. read past readBuffer[z-1] element*/
  printf("Received message '%s' from socket s[1]\n", readBuffer);
  
  
  system("netstat --unix -p");
  
  // CLOSE THE SOCKETS:
  // if cocket's File Descriptor is duplicated using dup() or dup2() function, 
  // only the last outstanding close() can actually close down the socket.
  //close(s[0]);
  //close(s[1]);
  
  //shutdown() d.n. release the socket's file unit bumber even when SHUT_RDWR is used; 
  //Socket File Descriptors remain valid and in use until the fuction close() is called to release it!
  shutdown(s[0],SHUT_RDWR);
  shutdown(s[1],SHUT_RDWR);
  
  system("sleep()");
  system("netstat --unix -p");
  
  puts("Done.");
  
  return 0;
  }
  ```
  

### 01LST03.c:

  
  ```
  /* Listing 1.3
  * *
  * * Client/Server Example Using socketpair(2)
  * * and fork(2):
  * */
  #include <stdio.h>
  #include <stdlib.h>
  #include <unistd.h>
  #include <errno.h>
  #include <string.h>
  #include <time.h>
  #include <sys/types.h>
  #include <sys/socket.h>
  #include <sys/wait.h>
  
  
  
  
  #ifndef SHUT_WR
  #define SHUT_RD 0
  #define SHUT_WR 1
  #define SHUT_RDWR 2
  #endif
  
  
  
  
  
  int main(int argc,char **argv) 
  {
    int z;				/* Status return code */
    int s[2];			/* Pair of sockets */
    char *msgp;		/* A message pointer */
    int mlen;			/* Message length */
    char buf[80];	/* Work buffer */
    pid_t chpid;	/* Child PID */
    
    //CREATE A PAIR OF LOCAL SOCKETS:
    //z=0 if socketpair() successful, else -1
    // socketpair(int domain, int type, int protocol, int fds[2])
    z = socketpair(AF_LOCAL,SOCK_STREAM,0,s);
    printf("Created socket pair with these File Descriptors: %d %d\n", s[0],s[1]);
  
    if ( z == -1 ) 
    {
      fprintf(stderr,"%s: socketpair(2)\n",
      strerror(errno));
      exit(1);
    }
    
    //Now fork() into two processes:
    //1. Launch child process using fork() command
    //2. load the return value of fork() into chpid and compare it agains pid_t - 1
    chpid = fork();
    printf("chpid: %d pid_t: %d ((pid_t)-1): %d\n", chpid, ((pid_t)+0), ((pid_t) - 1) );
    if ( chpid == (pid_t)-1 ) 
    {
      //Failed to fork into two processes:
      fprintf(stderr,"%s: fork(2)\n",
      strerror(errno));
      exit(1);
    }
    // CHILD PROCESS:
    else if ( chpid == 0 ) 
    {
      printf("Child Process: Parent PID is %ld\n",(long)getppid());
      printf("Child Process: Child PID is %ld\n",(long)getpid());
      //This is the child process (client):
      char rxbuf[80]; /* Receive buffer */
      close(s[0]); /* Server uses s[1] */
      s[0] = -1; /* Forget this unit */
      
      //Form the message and its length:
      msgp = "%A %d-%b-%Y %l:%M %p";
      mlen = strlen(msgp);
      printf("Child sending request '%s'\n",msgp);
      fflush(stdout);
      
      //Write a request to the server:
      z = write(s[1],msgp,mlen);
      
      if ( z < 0 ) 
      {
        fprintf(stderr,"%s: write(2)\n",
        strerror(errno));
        exit(1);
      }
      
      // Now indicate that we will not be writing  anything further to our socket, by shutting down the write side of the socket:
      if ( shutdown(s[1],SHUT_WR) == -1 ) {
        fprintf(stderr,"%s: shutdown(2)\n",
        strerror(errno));
        exit(1);
      }
      
      //Receive the reply from the server:
      z = read(s[1],rxbuf,sizeof rxbuf);
      if ( z < 0 ) {
        fprintf(stderr,"%s: read(2)\n",
        strerror(errno));
        exit(1);
      }
      
      //Put a null byte at the end of what we received from the server:
      rxbuf[z] = 0;
      
      //Report the results:
      printf("Server returned '%s'\n",rxbuf);
      fflush(stdout);
      
      close(s[1]); /* Close our end now */
      
    } 
    // PARENT PROCESS:
    else 
    {
      //This is the parent process (server):
      int status; /* Child termination status */
      char txbuf[80]; /* Reply buffer */
      time_t td; /* Current date & time */
      
      //printf("Child PID is %ld\n",(long)chpid);
      printf("Parent Process: Parent PID is %ld\n",(long)getppid());
      printf("Parent Process: Child PID is %ld\n",(long)getpid());
      fflush(stdout);
      
      close(s[1]); /* Client uses s[1] */
      s[1] = -1; /* Forget this descriptor */
      
      //Request a read; the parent process waits here for a request from the client:
      z = read(s[0],buf,sizeof buf);
      
      if ( z < 0 ) {
        fprintf(stderr,"%s: read(2)\n",
        strerror(errno));
        exit(1);
      }
      
      // Put a null byte at the end of the message we received from the client:
      buf[z] = 0;
      
      // Now perform the server function on the received message:
      time(&td); /* Get current time */
      
      strftime(txbuf,sizeof txbuf, /* Buffer */
      buf, /* Input format */
      localtime(&td)); /* Input time */
      
      // Send back the response to client:
      z = write(s[0],txbuf,strlen(txbuf));
      
      if ( z < 0 ) {
        fprintf(stderr,"%s: write(2)\n",
        strerror(errno));
        exit(1);
      }
      
      // Close our end of the socket:
      close(s[0]);
      
      printf("!!!chpid: %d\n", chpid);
      // Wait for the child process to exit. See text.
      waitpid(chpid,&status,0);
    }
  return 0;
  }
  ```
  