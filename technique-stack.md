brief graph
============
```
   ++++++++++++++++++++++++++++++++++++++++++++++++++++
    +                        | tag/resultsets printing +
    +------------------------+-------------------------+
    + oraReq.addHeader(s)... |   h.header / h.line ... +
    +--------------------------------------------------+ request/response converter layer
    +    request  API        |     response API        + client side / dispatcher side cache layer
    +--------------------------------------------------+ db instance routing (RAC / DG) 
    +   frame exchange layer  
    +  (request/response frame or control frame)  
    +--------------------------------------------------+  
    +  basic communication layer   
    + (direct TCP/UNIX socket or through HTTP tunnel)  
    ++++++++++++++++++++++++++++++++++++++++++++++++++++  
```
from basic to higher API
=========================

communication/processes layer
-----------------------------
* rely on UTL_TCP to connect oracle to dispatcher
* frame based
* multiplex
* dispatcher relay
* robustness design for communication

request/response protocol
----------------------
* head/body/end frame, session/error frame sequence
* request getter API
* basic output API

high input/print API
-----------------------
* JSON request body direct use(12c)
* tag API(x,m,t,l,...)
* JSON API(hierachical support)

for http servlet
---------------
* content-types(form based) auto transfer for oraReq headers
* response filters(gzip,digest,lmt/etag,...)
* file upload support
* session support
* custom request to oraReq headers mapping support

node functional
================

performance
------------
* hprof based
* ORACLE ASSM based

scalability
-----------
* RAC/DG cluster support
* noradle.handlerHTTP cluster by session cookie id cluster
* DCO service cluster support

monitor/console
---------------
* dnode based state monitor

caching support
---------------
* basic http lmt/etag to response 304 support
* server-side cache support
