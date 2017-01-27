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

> grep "krb" preset_trace.ltrace

[marten@radcli radcli]$ grep "krb" preset_trace.ltrace 
__xstat(1, "/etc/krb5.conf", 0x7ffcabb31250)                                                                    = 0
fopen("/tmp/adcli-krb5-ge93IX/krb5.conf"..., "wb")                                                              = 0x7fcf58bf0220
fwrite("includedir /tmp/adcli-krb5-ge93I"..., 1, 64, 0x7fcf58bf0220)                                            = 64
mkdir("/tmp/adcli-krb5-ge93IX/krb5.d", 0700)                                                                    = 0
setenv("KRB5_CONFIG", "/tmp/adcli-krb5-ge93IX/krb5.conf"..., 1)                                                 = 0
krb5_init_context(0x7fcf58bf0108, 0, 0x7fcf5745d7b8, 0x7fcf58bfe340)                                            = 0
krb5_cc_default(0x7fcf58bfe490, 0x7fcf58bf0110, 1, 0)                                                           = 0
krb5_cc_get_full_name(0x7fcf58bfe490, 0x7fcf58bfe8d0, 0x7fcf58bf0058, 0x7fcf58bfe8e0)                           = 0
gss_krb5_ccache_name(0x7ffcabb30ee8, 0x7fcf58c030f0, 0, 0)                                                      = 0
gss_krb5_ccache_name(0x7ffcabb30ee8, 0, 0, 0)                                                                   = 0
krb5_parse_name(0x7fcf58bfe490, 0x7fcf58bfe740, 0x7fcf58bf03e8, 0)                                              = 0
krb5_copy_principal(0x7fcf58bfe490, 0x7fcf58c05b00, 0x7fcf58c087e0, 5)                                          = 0
krb5_parse_name(0x7fcf58bfe490, 0x7fcf58c088a0, 0x7fcf58c087e8, 0)                                              = 0
krb5_parse_name(0x7fcf58bfe490, 0x7fcf58c05440, 0x7fcf58c087f0, 0)                                              = 0
krb5_set_password_using_ccache(0x7fcf58bfe490, 0x7fcf58bfe8d0, 0x7fcf58c08730, 0x7fcf58c05b00)                  = 0
krb5_free_data_contents(0x7fcf58bfe490, 0x7ffcabb30c90, 0x7ffcabb30b80, 0x7fcf58c05ba0)                         = 0
krb5_free_data_contents(0x7fcf58bfe490, 0x7ffcabb30ca0, 0x7ffcabb30b80, 0x7fcf58c05ba0)                         = 0
krb5_free_principal(0x7fcf58bfe490, 0x7fcf58c08810, 27, 0x7fffffe5)                                             = 0
krb5_free_principal(0x7fcf58bfe490, 0x7fcf58c088d0, 0x7fcf5745d770, 0)                                          = 0x7fcf58c088f0
krb5_free_principal(0x7fcf58bfe490, 0x7fcf58c088a0, 0x7fcf5745d770, 0x7fcf58c088f0)                             = 0x7fcf58c08980
krb5_free_principal(0x7fcf58bfe490, 0x7fcf58c05b00, 0x7fcf5745d768, 0x7fcf58c089f0)                             = 0x7fcf58c087d0
unlink("/tmp/adcli-krb5-ge93IX/krb5.d/ad"...)                                                                   = 0
krb5_cc_close(0x7fcf58bfe490, 0x7fcf58bfe8d0, 0x7fcf5745d770, 0x7fcf58c03110)                                   = 0
krb5_free_context(0x7fcf58bfe490, 0, 0, 0x7fcf58bfe960)                                                         = 433
rmdir("/tmp/adcli-krb5-ge93IX/krb5.d")                                                                          = 0
unlink("/tmp/adcli-krb5-ge93IX/krb5.conf"...)                                                                   = 0
rmdir("/tmp/adcli-krb5-ge93IX")                                                                                 = 0
[marten@radcli radcli]$ 

```

## Adcli function calls
```
 krb5_set_password_using_ccache (library/adenroll.c:834,)
   set_password_with_user_creds (library/adenroll.c:947)
     set_computer_password (library/adenroll.c:947)
       enroll_join_or_update_tasks (library/adenroll.c:1638)
       adcli_enroll_password (library/adenroll.c:1858)
```