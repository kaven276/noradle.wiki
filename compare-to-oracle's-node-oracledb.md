[node-oracledb Features](http://www.oracle.com/technetwork/database/database-technologies/node_js/index.html) to be compared
========================

* SQL and PL/SQL Execution
* Query results as JavaScript objects or array
* Binding using JavaScript objects or arrays
* Conversion between JavaScript and Oracle types
* Transaction Management
* Connection Pooling
* Database Resident Connection Pooling (DRCP)
* External Authentication
* Statement Caching
* Client Result Caching
* End-to-end tracing
* Oracle Database High Availability Features

compare to NORADLE one-by-one
=============================

SQL and PL/SQL Execution
------------------------
NORADLE prefer code all SQL in PL/SQL stored procedure to take advantage of these:
* better editor/IDE for SQL
* better format, better code beautifier
* no clumsy code with javascript and SQL mingled
* easy parameter binding with PL/SQL parameter than javascript
* guaranteed SQL parameter binding, avoid performance risk
* natural SQL statement caching in shared pool than client statement cache

Query results as JavaScript objects or array
--------------------------------------------
* NORADLE resultsets is just plain text and can be read on any text editor
* NORADLE SQL resultsets is denser data
* NORADLE SQL resultsets have meta data
* NORADLE multiple SQL with parent-children relation resultsets can be joined to build a hierachical javascript data or JSON text.

Binding using JavaScript objects or arrays
-------------------------------------------
NORADLE just support it, but support name-value(s) pair method or JSON request body method.
NORADLE's r.getx API can get input parameter easier.

NORADLE's servlet don't need to have parameter declarations,
it use HTTP-like method to get request and write response,
just more flexible.


Conversion between JavaScript and Oracle types
----------------------------------------------
For NORADLE NDBC, it support too. 
For NORADLE http handler, their are no javascript code need, avoid conversion natually.


Transaction Management
-----------------------
In NORADLE, every servlet/NDBC call is one transaction, just fine for web application.

Connection Pooling
--------------------
In NORADLE, all oracle server process for NORADLE is shared by all clients through NORADLE dispatcher.

NORADLE client use multiplexed single TCP connection to send concurrent request to dispatcher,
connection is pooled and is a virtual multi connections pool.

Database Resident Connection Pooling (DRCP)
-----------------------------------------------
NORADLE's dispatcher architecture who use dedicated background job queue processes,
is just a variant of DRCP.

External Authentication
-------------------------
By now, NORADLE have only configuration file based UID/password authentication.
but can integrate other method later.

Statement Caching
------------------
If SQL statement is in PL/SQL stored procedure code, 
and is executed in oracle server,
statement caching is natural supported.

Client Result Caching
---------------------
In NORADLE, you can use server result caching at your will

End-to-end tracing
-------------------
NORADLE support debug(on nodejs) an k_debug(on oracle) to trace.

Oracle Database High Availability Features
------------------------------------------
NORADLE will leverage RAC/DG instance to be combined to serve client,
provide hight availability and scalability.
The work is on going.