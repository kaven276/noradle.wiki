history
=============

The recent changes are list below:

* use node-store-based session, remove oracle GAC(global application context) based session store.
support session across different oracle instances among RAC instances, data-guard nodes, distributed databases
* oracle result-cache refresh mechanism prefer user session marker based update checker
* no longer rely on GAC for features, so oracle GAC memeory overlow will never occur, no GA required
* obsolete old complex printing/url API p(k_xhtp)/u, add new concise print API(x,m,tb,tr,sty,l)
that servlet code is formatted well for both plsql code and html/xml code
* noradle core have fine architecture, split to layers, servlet engine is just a http handler,
and can be easy integrated to connect/express like environment.
* support response filter plugin architecture, now support lines/resultsets format converters.
* All none core features is removed or refactored as internal plugins.
* old DCO(exthub+worker) call-out mechanism is removed,
use repeated NDBC call-in to listen to pipe message(as call-out request header/body)

future
==============

## Roadmap:

* one DBPool instance can hold oracle connections from different oracle instance among RAC, data-guard, distributed db.
and one request can route to the right connect among them.
* Good response caching, server cache that can serve requests even if it's session controled page.
* GAC based result cache version updater
*
* connection tunnel that let oracle to connect to node front positioned behind NAT
* better file upload/post design

communication path layer
=========================

client connect to dispatcher with websocket protocol
----------------------------------------------------
 
so dispatcher can listen behind a compliant http revered proxy, using any port.   
leverage existing HTTP authentication, network penetration convenience.

without NORADLE handlerHTTP node,
requests from browser can send through websocket protocol directly to dispatcher,
reduce process overhead.

request is just JSON data that stand for NORADLE dispatcher protocol header.


client connect to dispatcher using TLS
--------------------------------------

so client and server can authenticate each other securely.

long transaction across multiple request
----------------------------------------
client can use "connection keep-alive" to persist OSP,  
and send multiple request to the same OSP,  
OSP will not automatically commit at the end of servlet process 
until a request with connection:close header is served.

remove OSP server_control_t.timeout, the value is set by dispatcher
-------------------------------------------------------------------

On init stage or configure value change,
dispatcher send control frame to OSPs tell it that interval of keep-alive ping frames,
OSP will update its timeout value, use the new value to detect lost connection with dispatcher.