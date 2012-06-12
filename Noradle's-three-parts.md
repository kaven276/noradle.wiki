Noradle 是 NodeJS&Oracle 的合并写法，它包含三个部分

1. psp.web (PL/SQL stored procedure for web). web应用完全使用PL/SQL书写，NodeJS 作为 http 到 plsql 的代理
2. DB driver for javascript access. 可以直接调用 oracle 存储过程，使 javascript 具备了访问专业数据库的能力，实现了持久化
3. JS proxy for oracle external call. oracle 可以直接调用 node 代理服务，用以进行一切外部调用，使得 oracle 具备了完全的对外调用能力，可以用于任何网络协议的客户端。

