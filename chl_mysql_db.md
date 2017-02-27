### Name

> \<chl/mysql.h\>

chl_mysql_db, CHL MySQL database

### Declaration

```c 
void chl_mysql_db(char * database);
```

### Description

The *chl_mysql_db* function is used to select a MySQL database to be used.

### Arguments

- database: the database to be used.

### Return value

No return value.

***

### Examples

_main.c_
```c
#include <chl/chl.h>
#include <chl/mysql.h>

int main() {
    chl_set_default_headers();
    chl_print_headers();
    
    // Connect to MySQL server, leave database as NULL
    chl_mysql_connect("localhost", "user", "pass", NULL);
    // We select the database here instead
    chl_mysql_db("database");
    
    chl_mysql_close();
    return 0;
}
```