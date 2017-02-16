Welcome to the elstr wiki!


# Elstr 3.0 

## Compile the project:
There're 2 ways of compiling the project:


### grunt dev
Webpack watches the project files and compile them in the public 'dev' folder.
By default elstr-php takes the generated scripts from the 'public/app.dev/dev' folder.

By default all the Elstr projects work this way.


### grunt dev_live
A node server is created that watches and serves the files in the specified port.
Shares the same webpack configuration port can be changed if needed.
In the Gruntfile.js we'll need this configuration block:

>         "webpack-dev-server": {
>             options: {
>                 webpack: webpackConfig,
>                 publicPath: "/public/" + webpackConfig.output.publicPath,
>                 inline: true,
>                 progress: true,
>                 port: 8080
>             },
>             start: {
>                 inline: true,
>                 keepAlive: true,
>                 webpack: {
>                     devtool: "eval",
>                     debug: true
>                 }
>             }
>         },

To use the generated files, in the config.ini we need to add this line:

> public.libs.liveReloadHost = http://localhost:8080/

Port has to be the same one as in the grunt configuration.



