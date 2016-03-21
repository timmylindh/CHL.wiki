### Name

> \<chl/chl.h\>

chl_get_args, CHL get arguments

### Declaration

```c 
char chl_get_args(char *(** arguments), char * args);
```

### Description

The *chl_get_args* function is used to get the arguments [arguments] associated with the calling *CHL function*. 

### Arguments

- arguments: the address of a ** char variable. This is where the arguments will be put. Dynamically allocated.
- args: the *char * args* variable passed to the calling *CHL function*.

### Return value

On success: *the number of arguments found*, *0* if no arguments could be found.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

void print(char * args) {
    char ** arguments;
    chl_get_args(&arguments, args);

    fputs(arguments[0], stdout);
    fputs(arguments[1], stdout);
}

int main() {
    chl_func_append("print", print);
    chl_func("print", "'Hello', 'world'");
}
```

Output: `Helloworld`
