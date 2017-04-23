# QuickShow Users Guide

## Invocation
```
[~/proj/_build/quickbox/bin]$ ./quickshow --help                                                                                                                                          
quickshow [OPTIONS]

OPTIONS:

--abort-on-exception
        Abort application on exception
-c, --column-count number [default(2)]
--font-scale number [default(100)]
        font scale in %
--refresh-time 'string' [default(1000)]
        refresh time in msec
--config 'string'
        Application config name, it is loaded from {config}[.conf] if file exists in {config-path}, deault value is {app-name}.conf
--config-dir 'string'
        Directory where application config fiels are searched, default value: {app-dir-path}.
-b, --database 'string' [default(quickevent)]
--sql-driver 'string' [default(QPSQL)]
-s, --host 'string' [default(localhost)]
-p, --password 'string'
--port number [default(5432)]
-u, --user 'string' [default(quickevent)]
-e, --event 'string'
-n, --stage number
        If [~/proj/_build/quickbox/bin]$ ./quickshow --help                                                                                                                                          
quickshow [OPTIONS]

OPTIONS:

--abort-on-exception
        Abort application on exception
-c, --column-count number [default(2)]
--font-scale number [default(100)]
        font scale in %
--refresh-time 'string' [default(1000)]
        refresh time in msec
--config 'string'
        Application config name, it is loaded from {config}[.conf] if file exists in {config-path}, deault value is {app-name}.conf
--config-dir 'string'
        Directory where application config fiels are searched, default value: {app-dir-path}.
-b, --database 'string' [default(quickevent)]
--sql-driver 'string' [default(QPSQL)]
-s, --host 'string' [default(localhost)]
-p, --password 'string'
--port number [default(5432)]
-u, --user 'string' [default(quickevent)]
-e, --event 'string'
-n, --stage number
        If not set, the current stage number is loaded from database.
-h, --help
        Print help
--profile 'string' [default(results)]
        Profile name [startlist | results]
-d,--debug [domain[:LEVEL][,domain[:LEVEL]]]
         set debug domain and level
                 domain: any substring of source module, for example 'mymod' prints debug info from every source file with name containing 'mymod', mymodule.cpp, tomymod.cpp, ...
                 LEVEL: any of DEB, INFO, WARN, ERR, [D,I,W,E] can be used as well, default level is INFO
not set, the current stage number is loaded from database.
-h, --help
        Print help
--profile 'string' [default(results)]
        Profile name [startlist | results]
-d,--debug [domain[:LEVEL][,domain[:LEVEL]]]
         set debug domain and level
                 domain: any substring of source module, for example 'mymod' prints debug info from every source file with name containing 'mymod', mymodule.cpp, tomymod.cpp, ...
                 LEVEL: any of DEB, INFO, WARN, ERR, [D,I,W,E] can be used as well, default level is INFO
```
options can be stored in configuration file `quickshow.conf`
```
// copy file to directory where quickshow is installed
// for possible config values see: quickshow --help
{
    "profile": "results",
    "event": {
        "stage": 1,
        "name": "usti2017"
    },
    "connection": {
        "driver": "QSQLITE",
        //"host": "10.23.40.177",
        //"port": 5432,
        "database": "/home/fanda/ob/quick-events/budislav2015_test.qbe", // put file path here for QSQLITE connection
        "user": "quickevent",
        "password": "quickevent"
    },
    "application": {
        "refreshTime": 750,
        "fontScale": 150
    }
}
```
### Examples
`./quickshow -b "/home/fanda/t/ob/usti2017_test.qbe" --sql-driver QSQLITE --profile startlist --font-scale 150`
