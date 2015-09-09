standard http cache support
===========================

expire model
--------------
* h.expire
* cache.max_age
* cache.s-maxage

validation model
----------------

### use last_modified time weak validator

compute new last_modified time and compare it to request header if_modified_since;  
call h.last_modified(date) with all last_modified date of partials to got the latest time,  
h.last_modified(date) will update pv.max_lmt when new date is more recently.  
then compare with request header if_modified_since,  
if identical, servlet will escape from execution and return 304 not modified response.  
if not, servlet will print full page with response header Last-Modified:some-UTC-time

```plsql
h.last_modified(trunc(sysdate));
select max(a.last_ddl_time) into tmp.dt from user_objects a;
h.last_modified(tmp.dt);
h.check_if_not_modified_since;
```

### use last_scn weak validator

call h.last_scn(scn) will set/update pv.max_scn when new scn is newer.  
then compare with request header if-none-match:W/"SCN VALUE",  
if identical, servlet will escape from execution and return 304 not modified response.  
if not, servlet will print full page with response header ETag: W/"SCN VALUE"。

```plsql
select max(ora_rowscn) into tmp.scn from user_t a;
h.last_scn(tmp.scn);
h.check_if_none_match_scn;
```

### use auto digest(MD5) value validator

call h.etag_md5_on will trigger auto md5 digest computation when full page is generated.  
Before print the buffered response out, NORADLE check the digest value with if-none-match request header value.  
if identical, NORADLE will response with 304 not modified and empty response body.  
if not, NORADLE will output the full page with status=200, but add ETag:"MD5 VALUE".  
The auto digest validator is the easiest way to use in code and guarantee cache item is completely right.   
But auto digest method can not save servlet execution,  
it can only save network traffic between NORADLE client(DBDriver) and server(database).  

```plsql
h.etag_md5_on;
```

simple original server cache support
=====================================

how to trigger gateway cache mechanism
--------------------------------------

by default, cfg.GatewayCache=true,  
this will trigger NORADLE's internal gateway cache working and use default configuration.  
you can use cfg.GatewayCache = { ... } to further setup any configuration.  

which response will cached by gateway cache?
--------------------------------------------

response with header "Cache-Control:public" indicate the response can be cached in public cache especially gateway cache.  
But if request or response have header "Cache-Control:no-store", the response will not save in gateway cache.  
It's totally confirm to HTTP protocol specification.  

