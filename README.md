Brief Introduction
==================

What's NORADLE, what's the word mean?
--------------------------------------
NORADLE is the two words NODE and ORACLE combined,
imply NORADLE is for integration between NODE and ORACLE.

Nodejs ecosystem is thriving, while ORACLE is old brand and have largest share on DB market.
Nodejs lead to purely whole javascript web stack, bring great simplicity and creativity 
against the old traditional multi-languages stacks as J2EE, PHP.
ORACLE database is often the first and only choice for mission critical and enterprise information systems.

But so sorry, there are no trustable and simple software that can integrate 
between the best network/middleware app technique stack **nodejs** 
and the best database **oracle**.That' why NORADLE is brought to world by me.


the application scene of NORADLE
--------------------------------
* as nodejs-to-oracle access driver like JDBC, NORADLE call it NDBC
* use solely PL/SQL stored procedure to executing as http servlet without any other language including javascript
* let PL/SQL code to send message or call to nodejs service, extending PL/SQL's ability

the technical design principle of NORADLE
------------------------------- 
* simple TCP based internal protocol to connect client to oracle, not over 
[native db driver](https://github.com/kaven276/noradle/wiki/Why-I-didn't-choose-oracle-native-driver-wrapper-mode),
but http like request/response mode
* simple intuitive usage/API, simple internal supporting design, discard any dazed complex user/internal design
* not another db-driver only, but full duplex way integration between nodejs and oracle
* encourage all SQL in db, all business logic code in db, with PL/SQL
* with the support/leverage of nodejs, let PL/SQL alone, to support entire backend business logic
* layered design from basic frame dispatcher to high layer http servlet container
* support critical production requirement, reliable robustness, performance, availability and scalability

technical stack overview
------------------------

[basic network architecture](https://github.com/kaven276/noradle/wiki/The-creative-dispatcher-architecture-of-NORADLE)
```
clients  ======>  dispatcher  <-----  oracle processes
      (multiplexed)   ^
                 monitor/console
```

for details, see [technique-stack](https://github.com/kaven276/noradle/wiki/technique-stack)

installation and deployment
---------------------------
* ensure XMLDB is installed on oracle, and use it to set network access right to NORADLE
* install NORADLE schema [**PSP**](https://github.com/kaven276/noradle/tree/master/oracle) as core units on oracle side
* install NORADLE schema [**DEMO**](https://github.com/kaven276/noradle-demo) as demo app to test installation
* configure `server_control_t` table records for OSPs to connect to NORADLE dispatcher
* start NORADLE dispatcher with right configuration to listen for OSP,client and monitor/console
* start DEMO as http server who use PL/SQL servlet and check all is right

detail reference [deployment guide](http://docs.noradle.com/deployment.html)

Develop with NORADLE
=====================

Write PL/SQL servlet code
--------------------------

The very basic demo that use `r.getc` to get request parameter, call `h.write` to print response body.

```
create or replace procedure show_user_name_b is
  v user_tab%rowtype;
begin
  v.user_id := r.getc('uid');
  select a.* into v from user_tab a where a.user_id = v.user_id;
  h.content_type('text/plain');
  h.header('x-'||v.user_id, v.user_name);
  h.write('hello ' || v.user_name);
end;
```

There some points to note:

* use `table%rowtype` or `table.column%type` to define local variable(s) is very convenient and concise
* parameter binding in SQL is direct and simple
* use `r.getx` series API to get servlet input is relax and flexible versus PL/SQL procedure parameter binding
* note there are no parameters in the PL/SQL stored procedure, input/output is like PHP way
* you can call `h.write` to write response entity body
* you can call `h.header(name,value)` to set any name-value pair in response header
* you can call predefined h.header API like `h.content_type` to set particular name/value pair in response header

see all [basic input/output API]() 

Use NORADLE' basic API to access ORACLE
----------------------------------------


Use NDBC API to access ORACLE
-----------------------------

Use NORADLE's http handler to let PL/SQL stored procedure act solely as http servlet
------------------------------------------------------------------------------------

* respect all http features as it make sense

Advanced Features list
=======================

* hierachical resultsets support
* server-side session store
* converters
* multiple character set support
* RAC/DG for availability and scalability
* server-side cache