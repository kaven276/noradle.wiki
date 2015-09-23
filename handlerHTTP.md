introduction
===============

  `noradle.handlerHTTP` is standard connect/express compliant http handler,  
confirm to `function handler(request, response, next)` specification.  
It can be put in `http.createServer(*)` or `connect.use(*)`, `express.use(*)`,  
so you can integrate noradle servlet handler in a complex node app,  
but noradle doesn't support a direct way to run a http server.  

request info
=============================

http request info will be parsed by noradle and send to oracle by name/value pairs.

for how noradle map request info between http request and oracle request, 
see <https://github.com/kaven276/noradle/wiki/oraReq-control-headers>

form submit info
----------------

html form submit request with get method or post method that has content-type in 'application/x-www-form-urlencoded', 'multipart/form-data' will be automatically parsed into oraReq name/value(s) pairs by noradle.handlerHTTP.  

ajax post with 'application/json' content-type will be parsed into oraReq name/value(s) by default unless http header "post_json" is received.

If a form parameter name used both in URL and post entity, the URL part is override by post body part.

response filters
=================

* auto ETag using md5 for response body
* feedback anti repeated post
* resultsets to object/JSON
* gzip/deflate compression
* content-md5

auto ETag using md5 for response body
--------------------------------------

Noradle support md5 computation of original response as http response header ETag,
the computation occur at oracle side,
so a MD5 match between request and new result MD5 will save transfer of original response.

API:

* `h.etag_md5_on` will compute MD5 as ETag
* `h.etag_md5_off` will not compute MD5
* `h.etag_md5_auto` will compute MD5 if Noradle feel it deserve, it's just the same as off at now.

feedback anti repeated post
----------------------------



resultsets to object/JSON
--------------------------

if original response header Content-Type is "text/resultsets",
Noradle http server will convert it to javascript data object.

The following API will set Content-Type to "text/resultsets".

* `h.convert_json`
* `rs.print` it will call `h.convert_json` internally
* `h.convert_json_template` it will cause conversion to js data and apply it to a template of some template engine

For NDBC call, the final result is javascript data object,
for HTTP call, the final result is converted to JSON format
if Noradle find client will not do convert by itself.

For detail documentation, see [noradle data service](./noradle-data-service).

response compression
----------------------

### where to do zip?
  
* 如果页面压缩由 nodeJS 去做，带来的问题就是，nodeJS 侧的 cpu 负担会加大，而 nodeJS 可能只能利用一个CPU内核。
* node 做压缩，那么在 oracle 端，无论是采用 chunked transfer 还是完整长度传输，oracle 端的设计会大大简化。
* oracle db 服务器往往 cpu 都比较充足，而 cpu 相对 io 负载相对比较空闲，由此看在 oracle 侧做 gzip 是比较合适的。
* node 可以做 cluster 解决这个问题，同时，可以通过负载均衡服务器将负载分配到多台node中，而 gzip 算法其实也不太消耗CPU。
* NodeJS 负载均衡服务器是一个反向代理，可以根据 BSID 将请求分散到不同的 node 服务器上，因此可以完全保证会话。

考虑到 zip 可能会在做完 response conversion(在node侧执行) 后最后一步执行，因此在 oracle 侧根本就不能做，因此最终选择在 node 侧做压缩，并且是后处理的最后一个步骤。

### 支持那些压缩算法

支持 gzip/deflate 两种算法，因为在http 协议的压缩算法中，nodejs 就支持这两个。

### 启用机制

* request header Accept-Encoding include gzip or deflate
* response body byte length is greater than threshold or servlet say it must do compression

### control APIs

for all APIs, it must be true for compression that request header Accept-Encoding include gzip or deflate,

* `h.content_encoding_try` will do compression 
* `h.content_encoding_auto` will do compression if body length is greater than cfg.zip_threshold(default to 1k)
* `h.content_encoding_identity` will disable compression

content-md5 computation
------------------------

Noradle http server may compute MD5 hash value of the final response body,
it's just for response entity integrity check,
Noradle support it just for completeness of http protocol compliance.

API
* `h.content_md5_on` will enable computation of MD5 value for the response body
* `h.content_md5_off` will disable computation of MD5 value for the response body
* `h.content_md5_auto` will determine if compute MD5 automatically, it's just disable computation at now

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