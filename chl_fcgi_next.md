### Name

> \<chl/chl.h\>

chl_fcgi_next, CHL FastCGI next

### Declaration

```c 
char chl_fcgi_next();
```

### Description

The *chl_fcgi_next* function is used to wait for and accept incoming HTTP requests.

The function should be put in a loop, where it then sits idle and waits for a request to be issued. The handling of the request should be put inside the loop brackets.

### Arguments

No arguments.

### Return value

*1* if an HTTP request was found, *0* if an error occoured

***

### Examples

_main.c_

```c
#include <chl/chl.h>
#include <chl/fcgi.h>

int main() {
    // Wait for a request
    while(chl_fcgi_next()) {
        // Respond to request
        chl_set_default_headers();
        chl_print_headers();

        printf("Hello requester!");
    }
}
```
