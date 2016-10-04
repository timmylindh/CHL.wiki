### Name

> \<chl/chl.h\>

chl_view, CHL view

### Declaration

```c 
void chl_view(char * path);
```

### Description

The *chl_view* function is used to fetch the contens of a *view file* [path], as well as output the *standard HTTP headers*.

### Arguments

- path: the path to the view file

### Return value

No return value.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

int main() {
    // Import view file and output standard headers
    chl_view("index.vw");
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
