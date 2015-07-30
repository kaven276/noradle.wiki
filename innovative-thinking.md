brief list
===========

* nodejs/oracle 二元体，“网络应用/数据处理”异质结合，“开源技术/商业闭源”异质结合，“互联网技术/企业关键应用技术”结合，优势互补，取长补短，互相增强和扩展对方
* 直接基于TCP为 oracle 创建了另外一套 network/process architecture，但更为简练，更适合 node/http 环境访问，并从本质上继承了 oracle 自己的 shared server architecture 和 Database Resident Connection Pooling，并实现了 client single multiplexed connection
* 极简、直接、intuitive。只学习 javascript/plsql 编程语言，只需熟悉 browser/nodejs/oracle 环境，免中间件、应用服务器、web服务器。不过度包装API和框架，不滥用编程pattern和面向对象。最少的 overhead(parsing,type converting).


reference
==========

[oracle shared server architecture](http://oradoc.noradle.com/server.112/e10595/manproc001.htm#CIHDIDBD)
[oracle Database Resident Connection Pooling](http://oradoc.noradle.com/server.112/e10595/manproc002.htm#CHDGIJIA)