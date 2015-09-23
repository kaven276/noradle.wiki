NORADLE made good design for various aspect of risks to achieve robustness.

Brief
===========

The basic network nodes structure.
-----------------------------------

types of risks
-----------------
* sudden process quit
* network breakage (NAT state lost)
* abortion/exception in ongoing request/response cycle
* hard resource(like memory) leakage
* soft resource(like access slot/path) leakage
* buffer overflow
* invalid client's connection

NORADLE anti-risk designs
=========================

graceful quit for OSP
---------------------
When OSP decide to quit(kill signal received or maximum number of requests or maximum lifetime reached),
consider there can be new request send from dispatcher,
OSP will not quit immediately,
instead, OSP will send a quit wish frame to dispatcher telling it's about to quit.
If dispatcher find this OSP is in free state,
dispatcher will send a quit command frame to OSP to let OSP to quit immediate safely;
If dispatcher find the OSP is in use, processing request,
then when the corresponding response is fully completed,
dispatcher will not recycle the OSP for future request but send quit command to OSP to tell it quit immediate safely.

So, OSP never quit recklessly, NORADLE ensure safe quit of OSP.


graceful quit for dispatcher
-----------------------------
When NORADLE dispatcher got a kill signal,
it will not quit immediately.
Dispatcher will close its listening port,
and tell every connected process to safe disconnect from it.
For clients, when all pending request is finished,
client will disconnect from dispatcher;
for OSPs, close frame is send to them for free OSP or after busy OSP complete its current request processing,
and finally send TCP fin to close connection from dispatcher;
for monitor/console, dispatcher just disconnect from them.
So no pending processing will broke while the dispatcher gracefully quit.
If more than a number of seconds, there are still remaining connections to dispatcher,
dispatcher will forcibly quit unconditionally.

wrong type of client connect
----------------------------
all client/OSP/monitor node will connect to dispatcher to the solely one listening port.
At the head of every connection to dispatcher, it's node type number(int32),
dispatcher, OSP, monitor all have different type numbers,
so dispatcher can identify peer node type and use single port to service connections from all peer types.
A wrong type of client will likely not send the valid node type code in socket head,
such avoid wrong types of client to connect to dispatcher.

recover from socket error/fin
-----------------------------


timeout
-----------

NAT
----------

compensate error frame for every error in the cycle of request/response
-----------------------------------------------------------------------


avoid concurrent slot/path leakage
-----------------------------------
be cause the above feature,
NORDLE will always 

OSP quit to restart
---------------------
K_PMON will always keep a number of OSPs.