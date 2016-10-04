### Name

> \<chl/chl.h\>

chl_import, CHL import

### Declaration

```c 
void chl_import(char * path);
```

### Description

The *chl_import* function is used to fetch the contens of a *view file* [path].

### Arguments

- path: the path to the view file

### Return value

None.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

int main() {
    int sum;

    chl_set_default_headers();
    chl_print_headers();
    
    // Import view file
    chl_import("index.vw");
}
```

_index.vw_ (view file)

```html
....
<body>
Hello world!
</body>
....
```

Output: `.... <body> Hello world! </body> ....`
