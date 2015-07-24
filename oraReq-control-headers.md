oraReq headers is name/value(s) pairs,
just like [CGI](http://www.ietf.org/rfc/rfc3875) and [fast-cgi](http://www.fastcgi.com/) 
name/value pairs send to servlet.

for http request, according to request line and headers,
The following oraReq headers or name/value pairs can be set.

Suppose a request like this is got.

GET http://demo.noradle.com:80/gid1/demo/db_src_b.example/resultsets?p1=1&p2=2


execution headers
==================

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