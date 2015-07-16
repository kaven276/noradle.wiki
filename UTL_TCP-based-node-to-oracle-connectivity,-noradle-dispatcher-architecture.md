Through nodejs can not connect to oracle directly, oracle can use PL/SQL package UTL_TCP to connect to the outside world, provide a pathway to let node access oracle.

# basics

## oracle's native shared server architecture

Take a look at oracle dispatcher/shared server architecture,
all shared servers is started by oracle, and listen for requests picked on by dispatcher process,
all shared-mode client connected to dispatcher process,
put request to dispatcher, dispatcher put the requests to the common queue,
then first free available shared server can pick up the request,
do process, then put response to common queue to let dispatcher relay the response back to the right corresponding client.
dispatcher and shared server all connected to the common queue by shared memory.

## noradle use dispatcher to hold scheduler jobs's connection

In noradle, you execute `k_pmon.run_job` to start up a number of long running scheduler jobs 
(as compared to shared servers), 
the noradle's oracle server process, I called it OSPs, 
will connect to noradle dispatcher by UTL_TCP package
(as compared to the common queue),
so noradle dispatcher can hold all OSPs's connection.
when noradle dispatcher find a client request, it will send it to the first free available OSP.
So, it' very similar to oracle's native shared server architecture.
We do have our own "shared servers" dedicated for noradle node clients.

# client connection use multiplex

But different from common node db drivers,
how client connect to dispatcher is clever designed.

## simple client connection, simple concurrency control

A client can only connect to noradle dispatcher once,
if a client need more concurrent oracle access,
the client is not required to connect to dispatcher multi times
and hold multiple "connection objects".
One client can connection to noradle dispatcher using only target address and authentication info.

```
var noradle = require('noradle')
  , dbPool = noradle.DBDriver.connect(cfg.oracle_addr, {
    cid: 'test',
    passwd: 'test'
  });
```

The socket connection to noradle dispatcher is multiplex,
when client make a connection to noradle dispatcher,
noradle dispatcher will tell the client how many concurrent requests it can make,
for example 3 concurrent requests,
the client can now simultaneously send 3 request to noradle dispatcher.

## client concurrency limit is statically and dynamically controlled 

because of multiplex connection from client to noradle dispatcher,
noradle dispatcher can initially tell client first concurrency limit by check static configuration for the client.
When this client is not really consuming that much of OSPs,
and there are other client is lack of OSP,
noradle dispatcher can dynamically banlance concurrency limits for the clients,
so OSPs can be fully used.

On the other side, you are not enslaved to think hard how many connections the client should hold and change as need.

Another advantage, you can change client concurrency by signal running noradle dispatchers, not forced to restart any client to change the concurrency setting.

Now, we have OSP resource control, no any client can tell server side to take arbitrary OSP resources.
server controls, no client can hold unlimited resource. 
Do not worry about rogue client any more.

# auto reconnect / keep connected

client will retry connect to noradle dispatcher automatically,
if noradle dispatcher is restarted,
you are not forced to restart to let client reconnect to noradle dispatcher,
nor are forced to design client connectivity code to let it retry.
Auto-reconnect is supported by noradle internally, just trust it is ok.

# centralized statics/control from dispatcher, separate monitor/console app

For one client, how many request made, how many response completed, 
time summary for request queuing, waiting response, full response time?

noradle dispatcher will automatically collect the statistics by clients CID,
and provide JSON service to monitor/console app.

noradle monitor is a simple http monitor in the noradle package,
it will connect to noradle dispatcher to fetch statistic JSON data,
and show it in browser.

For statistics from client driver(like handlerHTTP),
noradle dispatcher will serve as a transparent proxy between
monitor/console app and client driver.
So monitor/console app need only connect to noradle dispatcher 
to monitor/control all active clients.

I will design control service to let console app to change the status or configuration of noradle dispatcher and client.