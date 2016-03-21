### Name

> \<chl/chl.h\>

chl_cookies, CHL cookies

### Declaration

```c 
char * chl_cookies(char * name);
```

### Description

The *chl_cookies* function is used to get the *value* associated with the cookie *[name]*.

### Arguments

- name: the name of the cookie.

### Return value

A *char pointer* to the string value of cookie. *0* if cookie is not found.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

int main() {
    chl_set_cookie("name", "Olof", NULL);
    chl_print_headers();

    char * value;

    if((value = chl_cookies("name")))
        fputs(value, stdout);
}
```

Output: `Olof`
