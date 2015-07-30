oraReq headers is name/value(s) pairs,
just like [CGI](http://www.ietf.org/rfc/rfc3875) and [fast-cgi](http://www.fastcgi.com/) 
name/value pairs send to servlet.

for http request, according to request line and headers,
The following oraReq headers or name/value pairs can be set.

Suppose a request like this is got.

GET http://demo.noradle.com:80/gid1/demo/db_src_b.example/resultsets?p1=1&p2=2

How noradle.handlerHTTP set oraReq.headers？
============================================

`noradle.handlerHTTP(dbPool [, OraReqHeadersConstructor] [, options])`   
will return a http handler
(constructor function, format like `function(req, res, next)`)

when a http request is route to noradle.handlerHTTP,
noradle will call its default internal OraReqHeadersConstructor,
(format like `function(req)`
it will recognize URL as this format 
`http(s)//dns:port//db_user/package.procedure/sub_path?query_string`,
if your http service use other url patten,
you must implement your own OraReqHeadersConstructor.

for example:
```
function OraHeaders(req) {
  // set custom name/value(s) pairs, normally derived from req
  this.x$xxx = req.xxx;
  // set done=true will bypass the noradle default oraReq headers setting process
  this.done = true
  // set done=false will call default header setter, and override it with this custom name/value(s)
  this.done = false
}
```

you can reference noradle internal default header setter at [here](https://github.com/kaven276/noradle/blob/master/lib/ReqBase.js),
how noradle set db request headers from http request can be learn from this source code.

execution headers
==================

introduction
-------------
as a http servlet engine, noradle defined a set of db request headers(name/value(s) pairs),
some of them will directly affect servlet execution
while others will only provide parsed http request information.

noradle provide `r.` APIs to get these predefined headers, see the table at next section

r.xxx mapping to oraReq headers
--------------------------------

* r.dbu: x$dbu
* r.prog: x$prog
* r.pack: x$pack
* r.proc: x$proc
* r.method: u$method
* r.protocol: u$protocol
* r.dns: u$dns
* r.sdns: u$sdns
* r.pdns: u$pdns
* r.host: h$host or u$hostname[:u$port]
* r.hostname: u$hostname
* r.port(pls_integer): u$port
* r.url: u$url
* r.pathname: u$pathname
* r.dir: u$dir
* r.subpath: u$spath
* r.qstr: u$qstr
* r.msid: u$msid
* r.bsid: u$bsid
* r.referer: h$referer
* r.ua: h$user-agent
* r.client_addr: a$caddr
* r.client_port: a$cport
* r.server_family: a$sfami
* r.server_addr: a$saddr
* r.server_port: a$sport
* r.user: derived from h$authorization
* r.pass: derived from h$authorization

header prefix classification
----------------------------

* u$xxx: url parts extracted from request line(and headers.host), such as dir, spath...
* h$headerName: http req.headers, but cookies removed
* c$cookieName: http request cookies
* x$xxx: execution target, which db user, which procedure to execute as servlet
* y$xxx: additional or auxiliary execution environment 
* a$xxx: client/server address info 
* i$xxx: identities like i$gid


x$dbu, x$prog, x$pack, x$proc
-----------------------------
x$dbu, x$prog specify with database schema use and with procedure to execute as servlet.  
x$pack and x$proc is automatically split from x$prog, no user side code need.  
x$dbu, x$prog is required headers.

for example:  
x$dbu=demo  
x$prog=db_src_b.example  
x$pack=db_src_b  
x$proc=example  

y$before, y$after
-----------------
specify which procedure to execute before/after the target x$dbu.x$prog procedure.  
It can be used to do authentication, authorization, logging works,   
It's a king of AOP support.

for example  
y$before=k_filter.before  
y$after=k_filter.after  

y$static
---------
the url prefix to link to static assets.

for example  
y$static=/fs/  

x$app
------
what app the request/servlet belong.  
It provide session scope, every server session store data belong to particular x$app.

for example:  
x$app=demo  

i$gid
------
for SAAS webapp, specify which group ID the url is for.  
It's often derived from u$sdns or u$dir.

for example  
i$gid=demo  

URL sections
==============

u$method
---------
http method. for example: u$method=GET


u$proto
--------
judge request from https or http protocol connection. for example: u$proto=HTTP

u$url
-------
the http request line's URL. for example: u$url=`http://demo.noradle.com:80/gid1/demo/db_src_b.example/resultsets?p1=1&p2=2`

u$pathname
----------
http request path from site root to path, without querystring.  
for example: u$pathname=`/gid1/demo/db_src_b.example/resultsets`

u$dir
------
a part of u$pathname, from root to before prog part.  
for example: u$dir=`/demo/`

u$spath
-------
a part of u$pathname, after dbu/prog part.  
for example: u$spath=`/resultsets`

u$qstr
-------
query string varchar2 data.  
for example: u$qstr=`p1=1&p2=2`

u$hostname, u$port
--------------------
derived from header host or request url. for example:  
u$hostname=`demo.noradle.com`  
u$port=`80`

u$pdns, u$sdns
---------------
for "demo.noradle.com", u$pdns is "noradle.com", u$sdns is "demo".  
"u$sdns" is often used in SAAS to identify which tenant is serve for.  
for example:  
u$pdns=noradle.com  
u$sdns=demo

c$MSID, c$BSID
================
stand for durable and session cookie values named by MSID/BSID,  
used to identify browser instance and enable browser session support.

server/client connection
=========================

a$sfami/a$saddr/a$sport
-----------------------
noradle.handlerHTTP http server's protocol(ipv4 or ipv6), listening ip address and port.

a$caddr/a$cport
---------------
peer/client's TCP address/port to connect to http server.


http headers
=============
same as original http headers

cookies
=============
each cookie sent to server has a name/value pair

form submit
=============

for http get or post with 'application/x-www-form-urlencoded', 'multipart/form-data',
all form item is send to oracle as name/value(s) pairs.