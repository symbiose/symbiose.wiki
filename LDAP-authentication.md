LDAP is available in Symbiose as an authentication provider.

Configuration
===

It's quite easy to setup LDAP authentication in Symbiose.

Setup LDAP
---

Edit the file `/etc/daos.json` and add/edit the `ldap` entry :
```json
{
    "ldap": {
        "callback": [
            "\\lib\\dao\\LDAPFactory",
            "getConnexion"
        ],
        "config": {
            "host":"localhost",
            "port":389,
            "baseDn":"dc=example,dc=org",
            "bindRdn":"cn=Manager,dc=example,dc=org",
            "bindPassword":"secret"
        }
    }
}
```

Change `host` and `port` to your server settings. You can also specify an URI in `host` (`port` will be ignored). If you do that, you can specify multiple LDAP servers by separating them with a space. In that case, if the first server is not available, the webos will use the second.

You also have to set `baseDn` to your base DN, `bindRdn` to a manager's RDN, `bindPassword` to his password.

Set LDAP as default authentication mode
---

Edit the file `/etc/managers.json` and add this attribute.
```json
{
	"user":"ldap"
}
```

You should be able now to login in Symbiose using your LDAP server.