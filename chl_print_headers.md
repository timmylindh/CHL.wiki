### Name

> \<chl/chl.h\>

chl_print_headers, CHL print headers

### Declaration

```c 
void chl_print_headers();
```

### Description

The *chl_print_headers* function shall output all the set headers in correct HTTP formatting.

### Arguments

No arguments.

### Return value

No return value.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>

int main() {
    char * val;
    
    chl_set_header("x-test", "test header");
    chl_set_header("x-owner", "Olof");
    
    chl_print_headers();
}
```

Output: `x-test: test header\r\nx-owner: Olof\r\n\r\n`