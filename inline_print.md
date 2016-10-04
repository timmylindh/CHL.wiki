### Name

> \<chl/chl.h\>

*[inline]* print, print

### Declaration

```c 
print(str1, ...);
```

### Description

The inline *CHL* function *print* is used to output strings *[str1]*. Note that the function takes an unspecified number of strings, which it will output.

### Arguments

- str: a string
- ...: more strings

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
<{ print("Hello world!"); }>
</body>
....
```
Output: `.... <body> Hello world! </body> ....`

#### Example 2, Multiple strings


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
<{ print("Hello world!", " My name is Peter."); }>
</body>
....
```
Output: `.... <body> Hello world! My name is Peter. </body> ....`