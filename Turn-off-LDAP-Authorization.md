1. auth.method change to ELSTR_Auth_Adapter_NoAuth
2. auth.includeAdapter change to "AuthAdapters/ELSTR_Auth_Adapter_NoAuth.php"
3. ; comments every other lines
4. Now you can login in with a random user name and password.

```
auth.method                                                     = ELSTR_Auth_Adapter_NoAuth
auth.includeAdapter                                             = "AuthAdapters/ELSTR_Auth_Adapter_NoAuth.php"
;auth.Zend_Auth_Adapter_Ldap.server0.host                       = ***
;auth.Zend_Auth_Adapter_Ldap.server0.useStartTls         	= ***
;auth.Zend_Auth_Adapter_Ldap.server0.accountDomainName 		= ***
;auth.Zend_Auth_Adapter_Ldap.server0.accountDomainNameShort	= ***
;auth.Zend_Auth_Adapter_Ldap.server0.accountCanonicalForm 	= ***
;auth.Zend_Auth_Adapter_Ldap.server0.baseDn                     = ****
acl.userRoles.role_admin.0 = whatever@intelliact-net.local

;acl.getRoles.method = Zend_Ldap
;acl.getRoles.Zend_Ldap.server0.host                 	= ***
;acl.getRoles.Zend_Ldap.server0.useStartTls          	= ***
;acl.getRoles.Zend_Ldap.server0.accountDomainName    	= ***
;acl.getRoles.Zend_Ldap.server0.accountDomainNameShort	= ***
;acl.getRoles.Zend_Ldap.server0.accountCanonicalForm 	= ***
;acl.getRoles.Zend_Ldap.server0.baseDn                  = ***
```