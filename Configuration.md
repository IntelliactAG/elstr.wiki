# CONFIGURATION

## PHP

Required Extensions

* php_ldap (this extension needs additional dll files on windows. Add libsasl.dll to the apache bin folder.)
* php_pdo
* php_pdo_mysql

Additional Extensions

* php_mbstring (for phpMyAdmin)
* php_mysqli (for phpMyadmin)
* php_soap (for SAP-Interface connections)

Starting from php.ini.production change the following default settings in php.ini:

### Configuration of the php.ini settings

```
date.timezone = Europe/Paris

display_errors = Off ( Use only On development sites)

extension_dir = "C:/php/ext"

session.save_path = "C:/sessions"

session.gc_maxlifetime = 864000
```

## Appache HTTP-Server

### Required Modules

* php5 or php7
* mod_rewrite
* mod_expires
* mod_deflate
* mod_filter


### PHP Configuration

```
# 
# Add to the end of the LoadModule section
LoadModule php5_module "C:/php/php5apache.dll"
#
AddHandler application/x-httpd-php .php
AddHandler php5-script php
#
# configure the path to php.ini
PHPIniDir "C:/php"
```


### Configuration of the htdocs directory without virtual host  (Example)

```
<Directory "C:\Programme\Zend\Apache2/htdocs">
    Options Indexes Includes FollowSymLinks MultiViews
    AllowOverride All
    Require all granted
    Satisfy all
    DirectoryIndex index.html index.php
</Directory>
```

### Configuration for the virtual host (Example)

```
<VirtualHost *:8086>
    ServerAdmin egli@intelliact.ch
    DocumentRoot "G:\elstr\public"
    ServerName yourserver

    # Configuration for Rewrite 

    # Configuration for Expires

    # Configuration for Deflate

    # Configuration for ETags

    <Directory "G:\elstr\public">
        Options Indexes Includes FollowSymLinks MultiViews
		AllowOverride all
        Require all granted
		Satisfy all
		DirectoryIndex index.html index.php
    </Directory>

</VirtualHost>
```

### Configuraton für Rewrite

```
#
# Configuration for Rewrite
# Use this on every server
RewriteEngine On
RewriteOptions Inherit
RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} !-d
RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI}\.php -f
RewriteRule ^(.*)$ $1.php [L]
```

### Configuration for Expires

```
#
# Configuration for Expires
# Do not use this on development sites
ExpiresActive On
ExpiresByType application/javascript "access plus 10 years"
ExpiresByType application/x-javascript "access plus 10 years"
ExpiresByType text/css "access plus 10 years"
ExpiresByType image/png "access plus 10 years"
ExpiresByType image/gif "access plus 10 years"
ExpiresByType image/jpeg "access plus 10 years"
ExpiresByType image/x-icon "access plus 10 years"
ExpiresByType image/svg+xml "access plus 10 years"
```

### Configuration for Deflate

```
#
# Configuration for Deflate
# Do not use this on development sites
# Use this configuration especially on sites with low bandwith connections
AddOutputFilterByType DEFLATE text/html text/css application/javascript application/x-javascript application/json
```

### Configuration for ETags

```
#
# Configuration for ETags
FileETag none
```

### Additional Modules


#### Module for SSL/TLS

* ssl_module

##### SSL/TLS Configuration

* Uncomment "Include conf/extra/httpd-ssl.conf"
* Configure SSL/TLS secured virtualhosts in conf/extra/httpd-ssl.conf as needed
* Because we use MultiView: In "mime_module" config add "AddType application/x-httpd-php .php"

##### Forced https redirect

* mod_rewrite is required for this to work
* Create a .htaccess file in the root folder of the virtualhost with the following content:

```
RewriteEngine On
# This will enable the Rewrite capabilities

RewriteCond %{HTTPS} !=on
# This checks to make sure the connection is not already HTTPS

RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R,L]
# This rule will redirect users from their original location, to the same location but using HTTPS.
# i.e.  http://www.example.com/foo/ to https://www.example.com/foo/
# The leading slash is made optional so that this will work either in httpd.conf or .htaccess context
```

#### Module for "Single Sign On" (SSO)

* mod_authn_ntlm

##### Add module to installation
A compiled version of this Module can be downloaded from here: https://www.apachehaus.com/cgi-bin/download.plx
Make sure that Apache- and VC-Version fit the versions of the actual installation!
Copy mod_authn_ntlm.so to the modules folder of the Apache installation

##### SSO Configuration

* Add "LoadModule auth_ntlm_module modules/mod_authn_ntlm.so" to httpd.conf
* Configure SSO enabled locations in httpd.conf as needed:

```
#
LoadModule auth_ntlm_module modules/mod_authn_ntlm.so

#
<Location "/applicationname*" >
	AuthName "Private location"
	AuthType SSPI
	NTLMAuth On
	NTLMAuthoritative Off
	<RequireAll>
		<RequireAny>
			Require valid-user
			#require sspi-user EMEA\group_name
		</RequireAny>
		<RequireNone>
			Require user "ANONYMOUS LOGON"
			Require user "NT-AUTORITÄT\ANONYMOUS-ANMELDUNG"
		</RequireNone>
	</RequireAll>
</Location>
```
* Configure SSO domain controller connections in config.ini

```
# SSO common configuration
sso.method                          = ELSTR_Sso_Adapter_Ntlm
sso.includeAdapter                  = AuthAdapters/ELSTR_Sso_Adapter_Ntlm.php
sso.ELSTR_Sso_Adapter_Ntlm.user = elstrservice
sso.ELSTR_Sso_Adapter_Ntlm.password  = $ervice4elstr
sso.ELSTR_Sso_Adapter_Ntlm.userFilter  = "(&(sAMAccountName={userId}))"

# SSO per Domain configuration
sso.ELSTR_Sso_Adapter_Ntlm.server.0.host    = 192.168.111.2
sso.ELSTR_Sso_Adapter_Ntlm.server.0.useStartTls   = false
sso.ELSTR_Sso_Adapter_Ntlm.server.0.accountDomainName   = intelliact-net.local
sso.ELSTR_Sso_Adapter_Ntlm.server.0.port            = 389
sso.ELSTR_Sso_Adapter_Ntlm.server.0.accountDomainNameShort = I
sso.ELSTR_Sso_Adapter_Ntlm.server.0.accountCanonicalForm  = 4
sso.ELSTR_Sso_Adapter_Ntlm.server.0.baseDn    = "dc=intelliact-net,dc=local"
```

### If IE blocks the server

Add the following lines below  mime_module configuration

```
AcceptFilter https none 
AcceptFilter http none 
EnableSendfile Off 
EnableMMAP off
```
