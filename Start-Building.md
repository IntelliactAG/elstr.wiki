This is the documentation how to get started with elstr. Read this carefully before asking for support. All example data is provided for a customer Acme and an application named Example

## Initial Project Setup

Create new project folder `/elstrCustomer<Customer>`

Create a new subversion repository named `/elstrCustomer<Customer>`

Checkout the subversion repository to your project folder

Export the repository `elstrTemplate/1.0` or `elstrTemplate/2.0` or `elstrTemplate/3.0` and copy the files and the structure to your project folder. You should have the following project structure now

```
elstrCustomer<Customer>
├─ application
│  ├─ classes
│  ├─ configs
│  └─ translations
├─ phplib
│   ├─ elstr
│   └─ zf
├─ public
│  ├─ app.dev
│  │  ├─ applicationName2 (elstr 2.x)
│  │  │  ├─ applicationName2.js
│  │  │  ├─ assets
│  │  │  └─ widgets
│  │  ├─ applicationName3 (elstr 3.x)
│  │  │  ├─ src (ignored on deployment, under webpack control)
│  │  │  │  ├─ images
│  │  │  │  ├─ fonts
│  │  │  │  ├─ css
│  │  │  │  └─ scripts
│  │  │  │     ├─ libs (helper classes)
│  │  │  │     ├─ components
│  │  │  │     │  ├─ sections
│  │  │  │     │  ├─ widgets
│  │  │  │     │  └─ utils
│  │  │  │     ├─ stores
│  │  │  │     ├─ actions
│  │  │  │     └─ constants
│  │  │  └─ assets (static assets) [optional]
│  │  ├─ shared
│  │  │  ├─ assets
│  │  │  ├─ widgets
│  │  │  └─ src (ignored on deployment, under webpack control)
│  │  │     ├─ images
│  │  │     ├─ fonts
│  │  │     ├─ css
│  │  │     └─ scripts
│  │  │        ├─ libs
│  │  │        ├─ components
│  │  │        │  ├─ sections
│  │  │        │  ├─ widgets
│  │  │        │  └─ utils
│  │  │        ├─ stores
│  │  │        ├─ actions
│  │  │        ├─ constants
│  │  │        └─ main.jsx
│  │  └─ dev (svn ignored)
│  │  │  ├─ applicationName3.main.js (built or compiled automactically of by deployment tool)
│  │  │  └─ other dependency files created by webpack
│  │  └─ dist (svn ignored)
│  │     ├─ applicationName3.main.js (built or compiled automactically of by deployment tool)
│  │     └─ other dependency files created by webpack
│  ├─ install
│  ├─ jslib (only for elstr 1.0 and 2.0)
│  │   ├─ elstr
│  │   └─ yui
│  ├─ services
│  ├─ api
|  └─ example.php
└─ tools
```


Rename all occurances of the application name

* `public/example.php` rename to `<application>.php` (update also the value of the constant `APPLICATION_NAME` within the file)
* `public/app.dev/example` to `public/app.dev/<application>`
* Only for elstr 1.0 and 2.0: `public/app.dev/example/example.js` to `public/app.dev/<application>/<application>.js`
* Only for elstr 3.0: In `public/app.dev/example/src/scripts/main.jsx` and the used components
* `package.json`
* `webpack.config` (in the first array)
* Adopt the redirects in the `index.php`

Commit your project structure to your subversion repository

Add all required libraries as external svn libraries. Do this by setting the property svn:externals to the repository url plus folder name. These are some basic examples:

* `phplib/elstr` -> property [svn:externals], value [`https://intelliact.svn.beanstalkapp.com/elstr/phplib/elstr/1.0 1.0`]
* `phplib/zf` ->property [svn:externals], value [`https://intelliact.svn.beanstalkapp.com/elstrlibraries/phplib/zf/1.11.6 1.11.6`]
* Only for elstr 1.0 and 2.0: `public/jslib/elstr` -> property [svn:externals], value [`https://intelliact.svn.beanstalkapp.com/elstr/jslib/elstr/1.0.dev 1.0.dev`] and or [`https://intelliact.svn.beanstalkapp.com/elstr/jslib/elstr/2.0.dev 2.0.dev`]
* Only for elstr 1.0 and 2.0: `public/jslib/yui` -> property [svn:externals], value [`https://intelliact.svn.beanstalkapp.com/elstrlibraries/jslib/yui/2.9.0 2.9.0`] and or [`https://intelliact.svn.beanstalkapp.com/elstrlibraries/jslib/yui/3.17.2 3.17.2`]

Update your subversion repository. All external libraries shoud be added now.

Copy the config files and modify the values. Add the new config files to the svn ignore list.

* `application/configs/config.ini.dis`t -> `application/configs/config.ini`
* `application/configs/versions.config.php.dist` -> `application/configs/versions.config.php`

Create a database (check credentials in the ini file)

Run the web installer for your new project at `public/install/index.php`