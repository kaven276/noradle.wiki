who use native driver?
======================

* node-oracle: [github](https://github.com/joeferner/node-oracle), [npm](https://www.npmjs.com/package/oracle )
* node_plsql: [github](https://github.com/doberkofler/node_plsql), [npm](https://www.npmjs.com/package/node_plsql)
* [oracle nodejs](http://www.oracle.com/technetwork/database/database-technologies/node_js/index.html)

traditional db access driver is very old
==========================================================================
oracle client/server communication protocol design is from old-time.
1992 Oracle7 is released, 1997 Oracle8 is released.
But now app level protocols are lean to be http protocol like,
to achieve the versatility of features and are more simple.

For reference[The Oracle Wire Protocol Driver](http://media.datadirect.com/download/docs/odbc/allodbc/index.html#page/userguide/rfi1363233878243.html#)

complex and error prone installation and configuration
=======================================================

below is the installation requirement of node-oracle

* Oracle Instant Client or Any Oracle Client is installed first
* Python, used by node-gyp
* C++ Compiler toolchain (GCC, Visual Studio or similar)
* set ENV variables OCI_LIB_DIR, OCI_INCLUDE_DIR, OCI_VERSION, NLS_LANG
* Create symlinks for libclntsh and libocci
* (Linux) Install libaio
* Configure the dynamic library path on your platform to include $OCI_LIB_DIR

Other than install oracle client software package,
you need ENV/os-lib/tool/symlink to let node-to-oracle driver to work!
But if it's not on linux, but on windows or MAC OS ?

**No No No, all items in the above list is not required at all for Noradle.**

  For Noradle, All you need to install on is just node and oracle,
there are no any types of oracle client driver required,
nor oracle instant client required.

  If you can install node and oracle on your server on any OS,
you can install noradle on your server.

You can just call oracle as data service, not full servlet
===========================================================
Node client connected to oracle, and submit SQL, 
but you cannot write a complete-functional servlet on PL/SQL stored procedure.

parameter is much overhead
----------------------------

when you have to code complex in bind, out bind, in out bind to call a stored procedure.

example from [node-oracledb API doc](https://github.com/oracle/node-oracledb/blob/master/doc/api.md)
```
ar bindvars = {
  i:  'Chris',  // default is type STRING and direction IN
  io: { val: 'Jones', dir : oracledb.BIND_INOUT },
  o:  { type: oracledb.NUMBER, dir : oracledb.BIND_OUT },
}
connection.execute(
  "BEGIN testproc(:i, :io, :o); END;",
  bindvars,
  function (err, result)
  {
    if (err) {
      console.error(err.message);
      return;
     }
    console.log(result.outBinds);
  });
```

but see noradle:

in noradle client code
```javascript
var dbPool = Noradle.DBDriver.connect([9009, 'localhost'], {cid : 'test', passwd : 'test' });
var dbc = new Noradle.NDBC(dbPool);
dbc.call('dbuser.package.procedure', {
   pNum:1,
   pStr:"hello",
   pDate:"2015-07-16 17:03:04"
  }, function(status, headers, page) {
...
};
```
in PL/SQL servet code
```plsql
  r.getn('pNum')  =>  number type: 1
  r.getc('pStr') => varchar2 type: hello
  r.getd('pDate') => date type: 2015-07-16 17:03:04
```

clumsy code
============
So, all ugly code will be produced, as
```
oracledb.getConnection(
  {
    user          : "hr",
    password      : "welcome",
    connectString : "localhost/XE"
  },
  function(err, connection)
  {
    if (err) {
      console.error(err.message);
      return;
    }
    connection.execute(
      "SELECT department_id, department_name "
    + "FROM departments "
    + "WHERE department_id = :did",
      [180],
      function(err, result)
      {
        if (err) {
          console.error(err.message);
          return;
        }
        console.log(result.rows);
      });
  });
```

1. you must code connection and handle error case, then use the connection
2. you leave sql code in javascript code, no compile-time check, no good auto format
3. if you have lots of sql for a servlet, you must call multiple times to oracle, network efficiency is not good

performance is bad
===================

overhead of c binding 的 marshal/unmarshal
------------------------------------------
大量且需要频繁通过 C Binding 调用 C library 的情况。这种场景下，往返参数的 Marshal/Unmarshal 的成本可能会大于 C Library 带来的性能提升。
see <http://developer.51cto.com/art/201403/431699.htm> for reference.

Statement Caching is required
-----------------------------

if repeated statement send to oracle, it will cause repeated parse, 
neglect performance.

but if all sql is executed in stored procedure, 
statement is natively cached and shared by all clients, 
performance is best.

db pool use multiple TCP connection
------------------------------------

have the problem or TCP handshake / lazy startup TCP problems.


so I decide not to use oracle native driver based mode to let node to connect to oracle.

see my another wiki for UTL_TCP based node-to-oracle connectivity

SQL should better be in PL/SQL stored procedure, not in clients or javascript code
=================================================

SQL in PL/SQL stored procedure got the following advantages over client side SQL:

* develop in IDE like "plsql developer" or "SQL developer"
* compile time check (syntax, right)
* guaranteed SQL parameter binding, improve performance
* execute on best prepared environment
* easy integration with PL/SQL code than javascript

But traditional native driver based mode lean to embed extrinsic SQL in javascript code reluctantly.

简单总结
========

1. 安装更简单，no（python,C++compiler,oracle instance client,env,symlinks,libaio,tnsnames.ora）
2. 没有connect的代码，不用检查是否是connect状态，直接调用 ndbc.call 就可以
3. beautiful code
4. data type simpler