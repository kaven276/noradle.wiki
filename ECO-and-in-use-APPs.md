ECO-System
===========

* see [noradle-demo](https://github.com/kaven276/noradle-demo)
for example app of noradle
that use http servlet, NDBC call, call-out features.

* see [noradle-cm](https://github.com/kaven276/noradle-cm)
for how to do *Software Configuration Management* with noradle app(PLSQL app).

apps in production
==================

以下生产系统基于 noradle 开发。

企号通
---------------
see [unidialbook](http://unidialbook.com)
for a noradle based production app.
It's a chinese language SAAS web app that serve address book for group customers,
developed for China Unicom(Tianjin).
And unidialbook have some shared plugin app like EXAM, they are all noradle based.

The webapp is just a bunch of http servlets implemented in PL/SQL using noradle.handlerHTTP.

The sms module and mobile-number detection module is implemented in nodejs
that use NDBC to access oracle and repeated NDBC call to receive messages/requests from oracle.

移动知识库和考试系统
------------------
see http://unidialbook.com/tjuc/question/ (需要有账号先通过企号通认证才能访问)。
企号通的扩展应用，直接利用企号通的用户管理和认证。  
architecture: bootstrap + knockout + noradle

实名制配送管理系统
-----------------
see http://realname.unidialbook.com/ (需要账号密码)
企号通的扩展应用，直接利用企号通的用户管理和认证。  
architecture: bootstrap + angularjs + noradle

Wanted projects
=================

* db objects explorer/editor
* pl/sql developer (web edition)
* pl/sql servlet performance analyzer viewer
* object-relation design demo
* cloud service
* server-side cache (nodejs based)
* realtime logminer viewer
* attr/tagp print API
* 火车票售票系统：支持排队、见票锁定、实时刷新功能

mongoose/MEAN
--------------

It should be a API like mongoose to access oracle based on noradle.

MEAN (mongoose+express+angular+nodejs)  
->  
OEAN (Oracle + express + angular + nodejs)

and some other integration

* socket.io -> noradle
* dnode -> noradle
