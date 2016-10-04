This is the standard Application Programming Interface for CHL. This page lists all of the available functions declared in the standard CHL [header file](https://github.com/it4e/CHL/blob/master/core/chl.h), and in any other header file related to CHL *(plugins)*. 

Click on any of the functions to view a more detailed page of them.

### Related Pages

- [Setup](https://github.com/it4e/CHL/wiki/Setup)<br />
- [Tutorial](https://github.com/it4e/CHL/wiki/Tutorial)<br />
- [Contribute](https://github.com/it4e/CHL/wiki/Contribute)<br />
- [Examples](https://github.com/it4e/CHL/wiki/Examples)<br />
- [FastCGI](https://github.com/it4e/CHL/wiki/FastCGI)


***
# API

## \<chl/chl.h\>

#### CHL functions for inline handling

- [chl_func()](https://github.com/it4e/CHL/wiki/chl_func)
- [chl_func_append()](https://github.com/it4e/CHL/wiki/chl_func_append)
- [chl_get_args()](https://github.com/it4e/CHL/wiki/chl_get_args)
- [chl_next_arg()](https://github.com/it4e/CHL/wiki/chl_next_arg)
- [chl_next_argf()](https://github.com/it4e/CHL/wiki/chl_next_argf)
- [chl_next_argi()](https://github.com/it4e/CHL/wiki/chl_next_argi)

#### CHL standard inline functions

- [import()](https://github.com/it4e/CHL/wiki/inline_import)
- [print()](https://github.com/it4e/CHL/wiki/inline_print)

#### Cookies

- [chl_cookies()](https://github.com/it4e/CHL/wiki/chl_cookies)
- [chl_delete_cookie()](https://github.com/it4e/CHL/wiki/chl_delete_cookie)
- [chl_set_cookie()](https://github.com/it4e/CHL/wiki/chl_set_cookie)

#### Error handling

- [chl_print_errors()](https://github.com/it4e/CHL/wiki/chl_print_errors)

#### FastCGI

- [chl_fcgi_init()](https://github.com/it4e/CHL/wiki/chl_fcgi_init)
- [chl_fcgi_next()](https://github.com/it4e/CHL/wiki/chl_fcgi_next)

#### HTTP Headers

- [chl_get_header()](https://github.com/it4e/CHL/wiki/chl_get_header)
- [chl_print_headers()](https://github.com/it4e/CHL/wiki/chl_print_headers)
- [chl_set_default_headers()](https://github.com/it4e/CHL/wiki/chl_set_default_headers)
- [chl_set_header()](https://github.com/it4e/CHL/wiki/chl_set_header)

#### POST and GET data

- [chl_get()](https://github.com/it4e/CHL/wiki/chl_get)
- [chl_getf()](https://github.com/it4e/CHL/wiki/chl_getf)
- [chl_geti()](https://github.com/it4e/CHL/wiki/chl_geti)
- [chl_post()](https://github.com/it4e/CHL/wiki/chl_post)
- [chl_postf()](https://github.com/it4e/CHL/wiki/chl_postf)
- [chl_posti()](https://github.com/it4e/CHL/wiki/chl_posti)

#### Views and view components

- [chl_import()](https://github.com/it4e/CHL/wiki/chl_import)
- [chl_view()](https://github.com/it4e/CHL/wiki/chl_view)

## \<chl/mysql.h\>

#### Configuration

- [chl_mysql_toggle_errors()](https://github.com/it4e/CHL/wiki/chl_mysql_toggle_errors)

#### Connection and database handling

- [chl_mysql_db()](https://github.com/it4e/CHL/wiki/chl_mysql_db)
- [chl_mysql_close()](https://github.com/it4e/CHL/wiki/chl_mysql_close)
- [chl_mysql_connect()](https://github.com/it4e/CHL/wiki/chl_mysql_connect)


#### Query handling

- [chl_mysql_free_result()](https://github.com/it4e/CHL/wiki/chl_mysql_free_result)
- [chl_mysql_next_row()](https://github.com/it4e/CHL/wiki/chl_mysql_next_row)
- [chl_mysql_num_rows()](https://github.com/it4e/CHL/wiki/chl_mysql_num_rows)
- [chl_mysql_query()](https://github.com/it4e/CHL/wiki/chl_mysql_query)




