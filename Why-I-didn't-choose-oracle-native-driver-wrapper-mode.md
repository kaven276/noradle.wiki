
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
But if it's not on linux, but on windows or macos ?


Node client connected to oracle, and submit SQL, 
but you cannot write a complete-functional servlet on PL/SQL stored procedure.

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

so I decide not to use oracle native driver based mode to let node to connect to oracle.

see my another wiki for UTL_TCP based node-to-oracle connectivity