How node connect to oracle?
============================

As before, noradle do not rely on oracle client driver,
so noradle can only leverage DBMS_TCP pl/sql package to reverse connect to node from oracle.
But there may be a large number of node clients want to access oracle,
We must set up different bunch of oracle server processes to reverse connect to different node clients.
So problem arrives, as below.

* different client run on different net address, listen on different port, so configuration is not easy。
 （must config psp.server_config_t, and set dbms_network_acl_admin privilege）
* there may be firewalls on the way from oracle to node clients, each require network configuration
* only support static concurrency quota, some client may be assigned more oracle server processes but be idle
 while other clients may 100% utilize its small amount of assigned oracle server processes but have a large waiting request queue.

so forward connection(compared to reverse connection) for client is required.

* 可以更快的连接到数据库，因为数据库到 in-hub 一直处于连接状态
* 支持从私网连接到公网上的数据库
* 支持一次性连接使用断开的程序快速从任何地点连接到库，比如cm工具，IDE
* 支持大量的作为 callout 请求接受节点，不用配置大量反向连接记录
* 允许通过 http tunnel 代理接入 noradle 服务
* 让服务器端不断的间隔尝试连接客户端不是太好


basics of dispatcher architecture
==================================

So, I developed dispatcher architecture for noradle.

The structure
-------------
```
clients  ->   dispatcher  <- oracle server processes
                   ^ 
            monitor/console
```
1. dispatcher process (on node) is center point in the architecture
2. every oracle server process use DBMS_TCP to connect to dispatcher, no knowing any existence of clients
3. oracle clients connect to dispatcher for only one TCP socket, multiplex concurrent requests on the only one socket
4. dispatcher monitor/console connect to dispatcher to get noradle status information and show by http or command line

dispatcher design considerations
-----------------------
* transparent frame/multiplex, ignorant about frame semantic
* support control frame with noradle data frame
* while serve many clients, it must be simple defined purpose, very stable, no like to change/add in future
* control concurrency quota for clients according to configuration, real load and available process resource
* support monitor/console ([dnode](https://github.com/substack/dnode) based), provide service

The mechanism for request/response flow
----------------------------------------

Dispatcher will hold all OSP connections, every OSP has a slot number from 1 to n called oSlotID.

Every client have a concurrency setting from dispatcher control frame, each concurrent request will seize a client slot from 1 to n called cSlotID.

1. When client make a new request, client check if it has free cSlotID to use.
2. If not found, the request will be queued in client until there are free cSlotID occurred.
3. If found, the request will sent to dispatcher by frames (header frame, body frame, ...).
3. Dispatcher will check if there are free oSlotID to use.
4. If not found, queue the client request frames on waiting queue.
5. If found, send the client request frames to OSP identified by the free oSlotID.
6. On oracle side, the request info is parsed and save in package variables,
they can be accessed by noradle API.
7. Then noradle PL/SQL servlet do business process and print out response back.
8. The response frames(header, body, session, css, ...) is send to dispatcher
9. dispatcher check its route table to find the right client socket to redirect the response frames to it
10. client got its response for the corresponding request, well done!

framed communication
--------------------

Every request/response is consist of type of frames,
and there are special purposed control frames like concurrency control, keep-alive frame, kill signal frame...

Frame data structure is this:

* cSlotID (int16)
* frame type id (uint8)
* flags (uint8)
* frame body length(int32), 0 for empty body
* frame body octets

For a noradle client request/response frame,
cSlotID is the greater than 0, 
and keep the same value for all the request/response frame.
OSP make response frame whose cSlotID is the same as the corresponding request it received.

For a control frame, cSlotID is always 0,
so wether is frame is noradle frame or control frame can be easy separated.

OSP multiplex
-----------------
The old OSP(oracle server processes) assignment schema is like circuit switching, resource utilization radio is low, the new dispatcher architecture let OSPs to service all clients, no clients can seize idle OSP while other clients is lack of OSPs.

Oracle has shared server architecture, client connect to oracle dispatcher, dispatcher put request info in a common queue, idle shared server process will pick up one request in the common queue and do its process, then put back the response to common queue and dispatcher, then write the response back to the right client. So all client connection can share all the shared server process, raise the process utilization radio.

Noradle dispatcher is much like it, but it is obvious much powerful and convenient to use.

### directly relay request if possiable
if there are free oSlotID, dispatcher will relay client request directly to the corresponding OSP, not queue it, quicker, less memory use.

### multiplex

One client connect dispatcher only once, multiplex concurrent request frames and control frames runs on the only one socket. TCP connection 3-roundtrip handshake is avoided and TCP slow startup mechanism is relieved, frame transfer performance on network is better.


dynamic OSP assignment for clients
-----------------------------------

On dispatcher startup, dispatcher send a concurrency setting control frame to every client that is connected to it,
tell the connected client how many concurrent requests it can send to dispatcher concurrently. It is based on dispatcher client configuration files.

When noradle system runs, some client's concurrency amount is lack, request queue became larger, the client will send a wait queue length report control frame to dispatcher to ask for more concurrency quota. Dispatcher then check if there are free oSlot, and may decrease other clients concurrency quota and give it the asking client.

Other
==============

special request/response frames
-------------------------------
* session response frame
* css link response frame

control frames
---------------
* to oracle keep-alive frame
* to oracle kill OSP frame
* from oracle want-to-quit indicator frame

oracle call-out frames
----------------------
