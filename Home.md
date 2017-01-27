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
