### Name

> \<chl/chl.h\>

chl_set_default_headers, CHL set default headers

### Declaration

```c 
void chl_set_default_headers();
```

### Description

The *chl_set_default_headers* function is used to define some default HTTP headers.

Default headers:

- *Content-type: text/html*
- *X-Powered-By: some_chl_version_val*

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
    chl_set_default_headers();
    chl_print_headers();
}
```

Output: `.... Content-type: text/html\r\n ......`
