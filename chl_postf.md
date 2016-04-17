### Name

> \<chl/chl.h\>

chl_postf, CHL POST float

### Declaration

```c 
float chl_postf(char * name);
```

### Description

The *chl_postf* function is used to fetch the value converted to a float of the *POST method variable* *[name]*.

### Arguments

- name: the name of the POST variable

### Return value

On success: *POST variable value converted to float*, *-1* if variable is not defined, if conversion to float could not be done or if an error occurred.

***

### Examples

Call CHL controller file *'index.chl'* with POST parameters (num1=40.2, num2=10.8)

```
POST index.chl HTTP/1.1

num1=40.2&num2=10.8
```

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

int main() {
    float sum;

    chl_set_default_headers();
    chl_print_headers();
    
    sum = chl_postf("num1") + chl_postf("num2");
    printf("The sum of %s + %s = %f", chl_post("num1"), chl_post("num2"), sum);
}
```

Output: `The sum of 40.2 + 10.8 = 51`
