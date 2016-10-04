### Name

> \<chl/chl.h\>

chl_fcgi_init, CHL FastCGI initialize

### Declaration

```c 
void chl_fcgi_init();
```

### Description

The *chl_fcgi_init* function is used to call the initialize function of other source files to clear buffers and reset variables between every call to *[chl_fcgi_next()](https://github.com/it4e/CHL/wiki/chl_fcgi_next)*.

Note that *chl_fcgi_next* calls this function automatically, so there is no need to call it manually.

### Arguments

No arguments.

### Return value

No return value.

***

### Examples

None.
