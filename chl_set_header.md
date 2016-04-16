### Name

> \<chl/chl.h\>

chl_set_header, CHL set header

### Declaration

```c 
void chl_set_header(char * name, char * value);
```

### Description

The *chl_set_header* function is used to define the header *[name]* with the value *[value]*.

### Arguments

- name: the name of the header
- value: the value of the header

### Return value

No return value.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

int main() {
    char * val;

    chl_set_header("x-test", "My name is Olof");
    val = chl_get_header("x-test");

    fputs(val, stdout);
}
```

Output: `My name is Olof`
