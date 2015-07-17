mechanism/design
================

static architecture
--------------------

```
clients  ======>  dispatcher  <-----  oracle processes
      (multiplexed)   ^
                 monitor/console
```

bootstrap
----------

1. oracle processes call UTL_TCP to connect to dispatcher
2. 

features
==========

## server controls

* every client have a virtual connection pool of oracle server processes on the single connection to dispatcher

## client take easy

client specified dispatcher address, use it simply

* client won't worry abort connection/dispactcher breakage and retry connect, it's automatically done
* client won't worry abort how many connections/concurrency it need, dispatcher will tell client
* client won't wait connected callback to send a request, client just send request, if connection to dispatcher is not established, noradle will just queue it, when connection is ok, all queued request will sent

## well utilized OSP

oracle server processes is well utilized

* a constant number of oracle server processes for noradle is kept, don't worry abort overwhelm of processes
* a single client can not keep redundant virtual OSP quota while other client is lack of OSP quota
* busy processes is reused for new request when it's freed, minimize process switch

## multiplexing

client's concurrent request send over a multiplexed TCP connection to dispatcher

* TCP three-steps handshake is avoided
* TCP slow startup is avoided
* OS resourced for network and file descriptor is minimized
* control frame is supported (keep-alive, kill node, concurrency quota setting, ...)

## single unified listening port

dispatcher listen just only one port,
different type of node will connect with type id in socket head,
so dispatcher can distinguish them and treat them accordingly.
OSPs, clients, monitors/consoles all connect to dispatcher's unified listening port.

* network management is easy
* support connect dispatcher by http tunnel, generally within the pure single http reverse proxy

## centralized statistics service

through runtime statistics is collected by dispatcher, client driver, OSP, 
dispatcher can get all statistics from all types of node,
so a monitor/console app can just connect to dispatcher to get all statistics,
very convenient, no network setup/configuration overhead.