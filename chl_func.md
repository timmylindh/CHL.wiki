### Name

> \<chl/chl.h\>

chl_func, CHL function

### Declaration

```c 
char chl_func(char * name, char * args);
```

### Description

The *chl_func* function is used to call a CHL function with the alias [name] and with the arguments [args].

### Arguments

- name: the alias for the function that will be called.
- args: the arguments that will be passed to the function [name].

### Return value

*1* if function is found, *0* if function is not found.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

void print(char * args) {
    char * arg = chl_next_arg(args);
    fputs(arg, stdout);
}

int main() {
    chl_func_append("print", print);
    chl_func("print", "'Hello'");
}
```

Output: `Hello`
