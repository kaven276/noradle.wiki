introduction
===============

  `noradle.handlerHTTP` is standard connect/express compliant http handler,  
confirm to `function handler(request, response, next)` specification.  
It can be put in `http.createServer(*)` or `connect.use(*)`, `express.use(*)`,  
so you can integrate noradle servlet handler in a complex node app,  
but noradle doesn't support a direct way to run a http server.  

map http/oracle request info
=============================

see <https://github.com/kaven276/noradle/wiki/oraReq-control-headers>

form submit info
----------------

html form submit request with get method or post method that has content-type in 'application/x-www-form-urlencoded', 'multipart/form-data' will be automatically parsed into oraReq name/value(s) pairs by noradle.handlerHTTP.  

ajax post with 'application/json' content-type will be parsed into oraReq name/value(s) by default unless http header "post_json" is received.

If a form parameter name used both in URL and post entity, the URL part is override by post body part.

response filters
=================

* resultsets to object/JSON
* content-md5
* auto ETag using md5 for response body
* gzip/deflate compression

configuration
=========================

`noradle.handlerHTTP(dbPool, options)`

options (most use in handlerHTTP plugins)

* server_name : 'Noradle - PSP.WEB', // specify the value of http response header "x-powered-by“
* favicon_path : path.join(__dirname, '../public/favicon.ico'), // where is the site's favicon icon at
* upload_dir : path.join(__dirname, '../upload'), // specify upload root directory
* upload_depth : 2, // can be 1,2,3,4, to split 16 byte random string to parts to avoid too big directory
* host_base_parts : 2, // specify the number of suffix parts in host dns name, the remaining head in host is host prefix
* zip_threshold : 1024, // if a Content-Length > this, Noradle psp.web will try to compress the response to client
* zip_min_radio : 2 / 3, // if compressed data length is less than the setting, compressed data can be used for cache
* accept_count : 10, // accept connection queue limits, when all oracle socket is in use, requests will go to queue.
* check_session_hijack : false, // if enable the browser session hijack detection
* use_gw_cache : true, // if NodeJS http gateway will cache response and serve future request when cache hit
* NoneBrowserPattern : /^$/, // all user-agent match this will not generate msid/bsid cookies automatically.

NOTE: ["lib/cfg.js"](https://github.com/kaven276/noradle/blob/master/lib/cfg.js)
set the default configuration for NodeJS side server, it's under version control and belong to the
product. So do not touch it if you don't want lose your work when update NORADLE to new version.
All the setting in lib/cfg.js has remarks and it's easy to understand.
