1. Alter the config.ini File as shown below

```
auth.method                                                     = ELSTR_Auth_Adapter_NoAuth
auth.includeAdapter                                             = "AuthAdapters/ELSTR_Auth_Adapter_NoAuth.php"
;auth.Zend_Auth_Adapter_Ldap.server0.host                       = 192.168.111.2
;auth.Zend_Auth_Adapter_Ldap.server0.useStartTls         	= false
;auth.Zend_Auth_Adapter_Ldap.server0.accountDomainName 		= intelliact-net.local
;auth.Zend_Auth_Adapter_Ldap.server0.accountDomainNameShort	= I
;auth.Zend_Auth_Adapter_Ldap.server0.accountCanonicalForm 	= 4
;auth.Zend_Auth_Adapter_Ldap.server0.baseDn                     = "dc=intelliact-net,dc=local"

acl.userRoles.role_admin.0 = whatever@intelliact-net.local

;acl.getRoles.method = Zend_Ldap
;acl.getRoles.Zend_Ldap.server0.host                 	= 192.168.111.2
;acl.getRoles.Zend_Ldap.server0.useStartTls          	= false
;acl.getRoles.Zend_Ldap.server0.accountDomainName    	= intelliact-net.local
;acl.getRoles.Zend_Ldap.server0.accountDomainNameShort	= I
;acl.getRoles.Zend_Ldap.server0.accountCanonicalForm 	= 4
;acl.getRoles.Zend_Ldap.server0.baseDn                  = "dc=intelliact-net,dc=local"
```

2. Now you can login in with a random user name and password.