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