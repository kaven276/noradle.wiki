oraReq headers is name/value(s) pairs,
just like [CGI](http://www.ietf.org/rfc/rfc3875) and [fast-cgi](http://www.fastcgi.com/) 
name/value pairs send to servlet.

execution headers
==================

x$dbu, x$prog, x$pack, x$proc
-----------------------------
x$dbu, x$prog specify with database schema use and with procedure to execute as servlet.  
x$pack and x$proc is automatically split from x$prog, no user side code need.  
x$dbu, x$prog is required headers.

y$before, y$after
-----------------
specify which procedure to execute before/after the target x$dbu.x$prog procedure.  
It can be used to do authentication, authorization, logging works,   
It's a king of AOP support.

y$static
---------
the url prefix to link to static assets.

x$app
------
what app the request/servlet belong.  
It provide session scope, every server session store data belong to particular x$app.

i$gid
------
for SAAS webapp, specify which group ID the url is for.  
It's often derived from u$sdns or u$dir.

URL sections
==============

u$method
---------
http method

u$proto
--------
judge request from https or http protocol connection

u$url
-------
the http request line's URL

u$pathname
----------
http request path from site root to path, without querystring

u$dir
------
a part of u$pathname, from root to before dbu/prog part

u$spath
-------
a part of u$pathname, after dbu/prog part

u$qstr
-------
query string varchar2 data

u$hostname, u$port
--------------------
derived from header host or request url

u$pdns, u$sdns
---------------
for "demo.noradle.com", u$pdns is "noradle.com", u$sdns is "demo".  
"u$sdns" is often used in SAAS to identify which tenant is serve for.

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
