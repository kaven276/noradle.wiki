NORADLE db access protocol is similar to [websocket protocol](http://www.rfc-editor.org/rfc/rfc6455.txt), in that:

* they all transfer messages
* they all fragment messages
* their fragment frame all have type, length, flags indicator and payload parts
* they all allow multiplexing
* they all have data messages and control messages
* they all have close control messages
* they all have ping/pong control messages
* their control messages are all not allowed to be fragmented

but NORADLE is for server-to-server process communication while websocket is for client-to-server communication,
and NORADLE protocol is designed for easy parsing/writing by PL/SQL，
so their design detail have much different.

concurrency
-----------
NORADLE allow for concurrent requests,
to recognize and differentiate each requests and their corresponding responds,
NORADLE use cSlotID from 1 to its concurrency quota number to number each request/response cycle in the running state.
The concurrent requests/responses can have their frames interleaved on wire,
not wait for each other to send complete message. 

while websocket can only interleave control messages in the fragments of a ongoing messages.
Different messages from one direction must not interleave their fragments,
and must send one by one.

message exchange vs request/response model
---------------------------------------

NORADLE use request/response model while websocket protocol is just for basic message exchange.

message type and frame type
----------------------------

websocket protocol have text/binary data types, while NORADLE have no idea about data types.
But NORADLE's message is learned from HTTP protocol,
a message must have header frame, end frame, may have body frames and session frame and error frame.
A NORADLE message can not arbitrary fragmented like websocket protocol.
All frame types of a NORADLE message is different while all fragment type of a websocket message is same.

A NORADLE request/response message can have these frame types
* HEADER: only have name/value(s) pair
* BODY: entity payload, can have more than one
* SESSION: used to update session data in client, and resubmit for the request from the same browser session
* END: stand for end of message
* ERROR: only used in response, stand for any exception

frame format
----------------------------
since PL/SQL is only capable of read/write int32,
so NORADLE frame header is made of 64-bits length.

* cSlotID 16-bit
* frame type 8-bit
* flags 8-bit
* payload length 32-bit

data mask
-------------

since NORADLE is for server-to-server communication,
they have no data mask to provide security.
If security is required, 
you can use any supporting stream layer like SSL/TSL to substitute the default direct TCP.

leverage http intermedia
------------------------

You can make client connect to NORADLE dispatcher through http tunnel,
while you can connect to websocket server through any supporting http proxy.