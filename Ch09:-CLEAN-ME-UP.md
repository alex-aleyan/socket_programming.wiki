### In this Sections:
* How to associate a socket with a FILE stream using fdopen(3)
* How to create and apply read and write FILE streams
* Issues concerning closing streams associated sockets
* Choosing and establishing the correct buffering technique for your FILE streams
* The interrupted system call issue.

###  STDIO 
* stdio(3) facility in Linux conforms to the ANSI C3.159-1989 standard which allows portability between platforms.
* The stdio(3) package issues read(2) and write(2) calls, "under the hood," when you use the standard I/O calls. 
* The standard I/O offers the convenience of getting a __line__ or __character__ at a time.
* The read(2) call cannot return to your application one text line. It returns as much data as it can, even multiple text lines.
* The standard I/O routines allow your application to write characters out one at a time without incurring large overhead while calling write(2) to write one character at a time is much more costly. 
* The standard I/O functions permit your application to work with convenient units of data of your choice.
* The stdio(3) package provides the capability to buffer your data, both for input and for output which significantly improves the I/O performance of your application when the form of communication permits.
* **STDIO Functions**:
  * ```fopen()```
  * ```fread()```
  * ```fgets()```
  * ```fwrite()```
  * ```fflush()```
  * ```fclose()```

### fdopen() associating socket with a stream:
* When working with file system's files, this method is used to open an FD to a file:
    
    ```
    FILE *in;
    in = fopen(pathname,"r");
    if ( in == NULL ) {
    fprintf(stderr,"%s: opening %s for read.\n",strerror(errno),pathname);
    exit(1);
    }
    ```
    
* To assosicate a socket with a stream, the **fdopen()** function is used:
    
    ```
    #include <stdio.h>
    FILE *fdopen(int fildes,const char *mode); </code> <code>
    int s; /* socket */
    FILE *io; /* stream */
    s = socket(PF_INET,SOCK_STREAM,0);
    …
    io = fdopen(s,"r+");
    if ( io == NULL ) {
    fprintf(stderr,"%s: fdopen(s)\n",strerror(errno));
    exit(1);
    }
    ```
    * ```int fildes``` is the integer file descriptor to use for performing I/O.
    * ```const char *mode``` the standard I/O mode to use as done with ```fopen()``` function.

### fclose() closing a socket stream:
* from ```man fdopen()```: the file descriptor passed to the function is "not dup'ed meaning the argument ```fildes``` is actually used for physical reads and writes.
* Due to the fact above, we don't want to use the ```close()``` function as it will close the File Descriptor instead of closing the socket stream.
* Use ```int fclose(FILE *stream)``` to close the socket stream! The ```fclose()``` performs next:
  - Flush any buffered data out to the file descriptor (whether file or socket). This results in a call to ```write(2)``` to the file descriptor, if there is any outstanding buffered data.
  - Close the underlying file descriptor used by the stream, using ```close(2)```.
  - Release the storage occupied by the buffers (if any), and the FILE structure itself. These are performed by calling the free(3) function.

### dup() Review duplicating an FD:
* UNIX allows multiple File Descriptors to refer to the same open file or a socket.
    
    ```
    #include <unistd.h>
    int dup(int oldfd);
    ```
    
* Calling ```dup()``` with the socket ```s``` as an input argument, you are returned a new file descriptor which also refers to the original socket ```s```. 
* After this duplication has been performed, however, the socket itself will be shut down by the kernel only when the last of these two file descriptors are closed (assuming shutdown(2) is not used).
    
    ```
    int s2; /* dup'ed socket */
    s2 = dup(s); /* duplicate */
    ```
    
### Using Separate Read and Write Streams:
* it is safer to open separate streams for input and output since the buffering of the stream plays a more complex role on one stream than it does for two separate streams. The Linux fdopen(3) man page indicates that for I/O streams it is often necessary for a fgetpos(3) call to be performed between switching from write to read modes and vice versa.
* using two separate streams for reading and writing yields little overhead and provides better overall buffering performance.
* When creating two separate streamd for Reading and Writing, each stream must use its own file descriptor thus use ```dup()``` so if one stream is closed using (```flose(tx_fd)``` for example), the other stream (```rx_fd``` for example) is not closed. Otherwise, if you are using the same file descriptor for both READ and WRITE streams, closing one stream will close another stream as well (which is undesirable).
    
    ```
    int s; /* socket */
    FILE *rx; /* read stream */
    FILE *tx /* write stream */
    s = socket(PF_INET,SOCK_STREAM,0);
    …
    rx = fdopen(s,"r");
    if ( rx == NULL ) {
    fprintf(stderr,"%s: fdopen(s,'r')\n",strerror(errno));
    exit(1);
    }
    tx = fdopen(dup(s),"w");
    if ( tx == NULL ) {
    fprintf(stderr,"%s: fdopen(s,'w')\n",strerror(errno));
    exit(1);
    }
    ```
    
* Once two streams established, you can safely use these functions on your rx stream:
  * ```fgetc(3)```
  * ```fgets(3)```
  * ```fputs(3)```
  * ```fputc(3)```
* Use of the separate streams eliminates buffer interaction and removes the need to call fgetpos(3) at various points in your program flow.
### Closing the Dual Streams:
* when you are finished with these streams, you must perform the following:
  * ```fclose(rx)``` to close the input stream.
  * ```fclose(tx)``` to close the output stream.
  * The preceding functions accomplishes the following:
    * Flushes any buffered writes for the writing stream.
    * Closes the underlying file descriptor.
    * Releases the buffers, if any.
    * Releases the stream managed by the FILE object.
  * Note: A failure to ```fclose(3)``` all streams created will lead to a very bad memory leak. This will also create a failure to properly close the underlying sockets. In a server, this failure will become readily apparent as the server continues to accept new clients and exhausts file descriptors and memory.

### Handling Interrupts:
* EINTR error (CTRL+C) indicates an **interrupted system call** has occurred. The error is returned when the **process** has been **signaled/interrupted**, and a **signal/interrupt handler** has been called to process the **interrupt routine**, and the **handler** has returned from its **interrupt routine** call. This error code is not returned by all function calls, but it is returned in instances in which the function call might __block__ for a long period of time (```fread()``` call waiting for incoming data on a socket may __block__ for a long time - recall that ```fread()``` is a **__buffered__ wrapper** for ```read()```; also true for ```fwrite()``` when a large volume of data is written to a socket).
* If while the **process/socket** is __blocked__ (a socket reading or writing for prolonged period of time), an **interrupt signal** is **received** and **handled**, the ```write()``` or ```read()``` function will return the **EINTR error** which __may__ cause the ```fwrite()``` or ```fread()``` function return the same error (some implementations of ```fread()``` and ```fwrite()``` do not forward this return value from underlying ```read()``` or ```write()``` function; depends on the **stdio** library implemented via **libc5** or via **glibc2**).
* It's always good to test the return value of ```fread()``` and ```fwrite()``` for the **EINTR** value expecially in production code!
    
    ```
    int ch;
    do {
    clearerr(rx);
    ch = fgetc(rx);
    } while ( ferror(rx) && errno == EINTR ); // retry if EINTR took place
    ```
    
* Handle **EINTR** in your code when (Always test for the **EINTR error** when calling functions affected by **signal/interrupt handling** in __production-level code__):
  * The source code might be ported to other UNIX platforms in addition to Linux.
  * You are experiencing sporadic EINTR errors in your application (this is always a strong indication).
  * The GNU C library has changed direction on its policy of hiding the EINTR error from the application.
* The list of commonly used functions affected by **signal/interrupt handling**:
  * ```connect(2)```
  * ```accept(2)```
  * ```read(2)```
  * ```writev(2)```
  * ```readv(2)```
  * ```write(2)```
  * ```recvfrom(2)```
  * ```sendto(2)```
  * ```select(2)```
  * ```poll(2)```

### Defining Buffer Operation:
* Using stdio provides you with the buffering feature.
* Buffered writes and reads reduce the frequency the system function write() or read() is called - increases the IO efficiency of the system's output!
* For example fgetc(3) fetches one character from a buffer. Only when the input buffer is empty, it requests more data to be read in using the read(2) system call.
* When the underlying file descriptor of a stream is a terminal device, the I/O under Linux will be line buffered (buffered one line at the time). On the other hand, files are usually fully buffered (buffered in large blocks).
* The three basic modes of FILE stream buffering:
  * **Fully buffered (or "block" buffered)** - the write does not occur until fflush() is called! Thus, must apply fflush(3) at the point where you want a physical write to take place to the socket. Otherwise, the data sits in an output buffer, while the application waits for a response, because the output data was never sent.
  * **Line buffered** - useful when your socket interaction is text line based. Using line buffered mode means that you are never forced to call upon ```fflush(3)``` to force the last text line to be written to the socket.
  * **Unbuffered** - loses efficiency of buffered FILE stream, but makes ```fflush()``` call unnecessary.
    * If your network application is experiencing hangs, the cause might be output buffering. Change the buffering on your output streams to "unbuffered mode" for testing. If the problem vanishes, then you need some calls to fflush(3) added to the appropriate places. Alternatively, you could reconsider the buffering mode being used by the application.
* Function synopses:
    
    ```
    #include <stdio.h>
    int setbuf(FILE *stream,char *buf);
    int setbuffer(FILE *stream, char *buf, size_t size); // same as setvbuf(stream, NULL, _IOFBF, 0);
    int setlinebuf(FILE *stream); // same as setvbuf(stream, NULL, _IOLBF, 0);
    int setvbuf(FILE *stream, char *buf, int mode, size_t size);
    ```
    
    ```
    setvbuf(tx,NULL,_IOLBF,BUFSIZ);
    setlinebuf(tx); /* Line Buffered Mode */
    ```
    
  * ```FILE *stream``` is the FILE pointer of the stream that is to be affected.
  * ```char *buf``` is the pointer to the buffer being supplied. This pointer can be NULL. If a buffer is required, and NULL is supplied, then an internal buffer is allocated instead.
  * ```size_t size``` is the size in bytes of the buffer provided (by argument buf), or the size of the internal buffer to be allocated.
    * ```BUFSIZ``` macro is the suggested buffer size as defined by the include file stdio.h
  * ```int mode``` is the buffering mode to be used.
    * ```_IOFBF``` Input and/or output on the stream will be fully buffered.
    * ```_IOLBF``` Input and/or output will be line buffered.
    * ```_IONBF``` Input and/or output will not be buffered at all.
* Linux documentation indicates that these functions might be called at any time to change the buffering characteristics of the stream.
* The non-setvbuf(3) calls are aliases to the function setvbuf(3), which performs the operation.
* If your code must be portable to other UNIX platforms, then you must only call the buffer adjustment functions before I/O calls have been made on the streams affected.
### mkaddr() function:
* mkaddr() is the subrouting function which accepts an __input string__ that consists of an **IP number** and an __optional__ **port number**, or a **hostname** and __optional__ **port number**. 
  * The **port number** can also be a __Symbolic Internet Service Name__ such as **telnet** or **ftp**.
    
    ```
    int mkaddr(void *addr, int *addr_len, char *str_addr, char *protocol);
    ```
    
* ```void *addr``` used as a return and points to the receiving socket address structure that is being returned. Must __**NOT**__ be **NULL**.
* ```int *addr_len``` used as a return; the pointer to an integer value which specifies the length of the created address in ```addr``` when the function returns.
* ```char *str_addr``` the symbolic **hostname** and __optional__ **port number** (or service). A null pointer implies a string value of "*".
  * contains two components separated by a colon character ```host_name:service```.
    * ```host_name``` can be:
      * an IP address; Ex: 192.168.40.40
      * hostname such as sunsite.unc.edu
      * An asterisk meaning **INADDR_ANY**.
    * the ```:service``` are optional within the ```str_addr``` and can take on these values:
      * A port number; Ex: ```:8080```
      * A service name; Ex: ```:telnet```
      * An asterisk meaning the ```bind()``` function will be used to assign the **port number**; Ex: ```*```
* ```char *protocol``` specifies the protocol that this service will be using. A null pointer implies the protocol string "tcp".
* The function's **return** value can be:
  * ```0``` indicates the success of conversion.
  * ```-1``` indicates that the host part of the string was invalid, or that the hostname was unknown.
  * ```-2``` indicates that the port number was invalid, or that the service name was unknown