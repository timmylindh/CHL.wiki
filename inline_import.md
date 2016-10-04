### Name

> \<chl/chl.h\>

*[inline]* import, import

### Declaration

```c 
import(path);
```

### Description

The inline *CHL* function *import* is used to fetch the contens of a file *[path]*. Should be called in an inline way, preferably inside of a *view file*.

### Arguments

- path: the path to the file

### Return value

No return value.

***

### Examples

_main.c_

```c 
#include <chl/chl.h>
#include <stdio.h>

int main() {
    // Import view file
    chl_view("index.vw");
}
```

_index.vw_ (view file)

```html
....
<body>
<{ import("hello.vc"); }>
</body>
....
```

_hello.vc_ (view component file)

```html
Hello world!
```

Output: `.... <body> Hello world! </body> ....`
