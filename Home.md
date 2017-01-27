Welcome to the radcli wiki!

Goal: Radcli supports authenticating with username/password. Figure out how to support authentication using a keytab and principal name.

The library will support the below steps. Authenticating to Active Directory using a keytab file and a principal name.

# Use a keytab and a principal name when authenticating 

## Create a keytab file
```
ktutil
addent -password -p Administrator@EXAMPLE.COM -k 1 -e RC4-HMAC
- enter password for username -
wkt realmad.keytab
q
```

# Heading 1