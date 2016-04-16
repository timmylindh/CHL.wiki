### Name

> \<chl/chl.h\>

chl_get_header, CHL get header

### Declaration

```c 
char * chl_get_header(char * name);
```

### Description

The *chl_get_header* function is used to get the *header* associated with the *[name]*. Works only on headers that you have set yourself.

### Arguments

- name: the name of the header

### Return value

Header value, or *0* if header is not defined.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

int main() {
    char * val;
    
    chl_set_header("x-test", "test header");
    val = chl_get_header("x-test");
    
    fputs(val, stdout);
}
```

Output: `test header`