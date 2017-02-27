### Name

> \<chl/mysql.h\>

chl_mysql_toggle_errors, CHL MySQL toggle errors

### Declaration

```c 
void chl_mysql_toggle_errors(char state);
```

### Description

The *chl_mysql_toggle_errors* function is used to toggle whether to turn on or off automatic MySQL error printing, depending on the value of the *state* variable. Default is for it to be turned on.

### Arguments

- state: *1* to turn on automatic error printing, *0* to turn it off.

### Return value

No return value.

***

### Examples