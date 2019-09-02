### Socket Options:
  - ```getsockopt()```: retrieves socket option values.
  - ```setsockopt(2)```: configures socket option values.

### Getting Socket Options:
  - a subroutine library function often needs to determine the current socket options set for a socket since the subroutine function has no prior knowledge of what was done with the socket (since the socket was passed to it as an argument).
  - The application might also need to know things such as the optimal buffer size to use, which is determined by the system defaults.
  - Use ```getsockopt()``` to inspect socket options set:
      
      ```
      #include <sys/types.h>
      #include <sys/socket.h>
      
      int getsockopt( int s, 
                      int level, 
                      int optname, 
                      void *optval, 
                      socklen_t *optlen);
      ```
      
  - ```int s```: the socket s from which to inspect the option.
  - ```int level``` the protocol level at which the option is to be inspected.
    - ```SOL_SOCKET``` used to access socket level options (this chapter).
    - ```SOL_TCP``` used to access TCP level options.
  - ```int optname``` the option optname to inspect.
    - when level value is set to ```SOL_SOCKET```: ```SO_REUSEADDR```
    - when level value is set to ```SOL_SOCKET```: ```SO_KEEPALIVE```
    - when level value is set to ```SOL_SOCKET```: ```SO_LINGER```
    - when level value is set to ```SOL_SOCKET```: ```SO_BROADCAST```
    - when level value is set to ```SOL_SOCKET```: ```SO_OOBINLINE```
    - when level value is set to ```SOL_SOCKET```: ```SO_SNDBUF```
    - when level value is set to ```SOL_SOCKET```: ```SO_RCVBUF```
    - when level value is set to ```SOL_SOCKET```: ```SO_TYPE```
    - when level value is set to ```SOL_SOCKET```: ```SO_ERROR```
    - when level value is set to ```SOL_TCP```: ```SO_NODELAY```
  - ```void *optval``` the pointer optval pointing to the receiving buffer for the option value.
  - ```socklen_t *optlen``` the pointer optlen pointing to both the input buffer length, and the returned option length values.
  - **return value** 
    - returns **zero** when successful. 
    - returns **-1** when an error occurs, and the external variable errno contains the nature of the error.