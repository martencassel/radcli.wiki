# adcli_conn_connect:

-- Cannot connect to domain controller
-- Cannot authenticate
--    Cannot login using username and/or password
--    Cannot login using credentials cache

## If adcli_conn_connect succeeds then it will return return code ADCLI_SUCCESS. Otherwise an error code.
```

result = adcli_conn_connect
throw exception if result != ADCLI_SUCCESS

VALUE cAdCliException;
...
rb_raise(cAdCliException, "adcli_conn_connect: %s", adcli_get_last_error());


adcli_error = adcli_conn_connect(... 

if(adcli_error)
    rb_raise(cAdCliException, "adcli_conn_connect: %s", adcli_get_last_error());


```

# adcli_conn_new:

```
require 'radcli'
adconn = Adcli::AdConn.new("example.com")
```

```
adcli_conn * adcli_conn_new (const char *domain_name)
```

```
set_login_user
set_user_password
set_domain_realm
set_domain_controller
adconn.connect
```