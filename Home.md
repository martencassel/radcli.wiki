Welcome to the radcli wiki!

Goal: Radcli supports authenticating with username/password. Figure out how to support authentication using a keytab and principal name.
 
# Use a keytab and a principal name when authenticating 

## Create and use a keytab file
```
>ktutil
addent -password -p Administrator@EXAMPLE.COM -k 1 -e RC4-HMAC
- enter password for username -
wkt realm_ad.keytab
q
```

```
> kdestroy
> kinit Administrator@EXAMPLE.COM -k -t realm_ad.keytab; 
> klist
Ticket cache: KEYRING:persistent:1000:1000
Default principal: Administrator@EXAMPLE.COM

Valid starting       Expires              Service principal
2017-01-27 10:30:00  2017-01-27 20:30:00  krbtgt/EXAMPLE.COM@EXAMPLE.COM
	renew until 2017-02-03 10:30:00

```

# Preset a computer using the principal name and the credentials cache (-C option).

```
> adcli preset-computer server_temp -D example.com -U Administrator -C
```

```
> ltrace -o preset_trace.ltrace  adcli preset-computer server_temp -D example.com -U Administrator -C
computer-name: server_temp

> grep "krb5_cc" preset_trace.ltrace 
krb5_cc_default(0x7fcf58bfe490, 0x7fcf58bf0110, 1, 0)                                                           = 0
krb5_cc_get_full_name(0x7fcf58bfe490, 0x7fcf58bfe8d0, 0x7fcf58bf0058, 0x7fcf58bfe8e0)                           = 0
gss_krb5_ccache_name(0x7ffcabb30ee8, 0x7fcf58c030f0, 0, 0)                                                      = 0
gss_krb5_ccache_name(0x7ffcabb30ee8, 0, 0, 0)                                                                   = 0
krb5_cc_close(0x7fcf58bfe490, 0x7fcf58bfe8d0, 0x7fcf5745d770, 0x7fcf58c03110)                                   = 0
[marten@radcli radcli]$ 

```

## Adcli function calls
```
 krb5_set_password_using_ccache (library/adenroll.c:834)
   set_password_with_user_creds (library/adenroll.c:947)
     set_computer_password (library/adenroll.c:947)
       enroll_join_or_update_tasks (library/adenroll.c:1638)
       adcli_enroll_password (library/adenroll.c:1858)
```