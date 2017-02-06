```
result = adcli_conn_connect
throw exception if result != ADCLI_SUCCESS
```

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