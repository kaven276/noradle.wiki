
服务端生成完整页面(web1.0)
===================

优势
------
* 使用 Tag API，代码简练，开发简单，数据就在plsql身边，好对应
* 可以参考数据库数据和会话数据，处理非常复杂的情形

问题
---------
  全部信息都在服务器端页面，在服务器端包含所有该页面的资源，
对一些不同页面都要引用的部分独立出单独的模块，供大家调用即可，
开发非常简单。

  但是问题在于传统的服务器端页面会造成以下两个问题：

1. 资源，包括框架、基础支持javascript软件包、基础支持css框架软件包都会不断的重复加载
2. 出现前后页面空档期的白屏

服务端负责提供主 page/partial(web1.5/AJAX)
==============================================

在服务器端调用 TAG API 输出页面，
然后通过 ajax 加载页面中的各个局部小页面内容，
通常 partial 中之包含必要的标签，不包含 html/head/body 等结构标签。

也可能通过 iframe/frameset 来加载资源(而不是数据)

在 web1.5 模式下，服务器端的代码依然融合了数据和展示，
和 web1.0 比，只是将原来集中的页面合成工作放到了浏览器端完成。

此模式下可选的防重复处理和加载的方案
---------------------------------

* iframe/frameset 包含的
* SPA(single page app, ajax load with push state)

iframe/frameset 方式只能共享基础javascript库，但是不能共享css库，
同时还存在加载以下问题：
* 加载完要将内容填满iframe，并撑开iframe
* 滚动iframe/frame中的内容可能存在问题

因此还是倾向于使用 ajax with push-state 的方案。

服务端只负责提供数据(web2.0/AJAX/REST)
========================================

优势
---------

* 开发人员可以像开发客户端应用一样，开发静态网站，然后带入动态数据
* NORADLE 服务端只提供数据，则前端可以自由技术选型，可以考虑使用jade等语言，使用harp进行编译。
* 前后端开发使用完全不重叠的技术集，有利于分工，有利于分别调试
* PLSQL代码不带有UI成分，基本上可以全英文，有利于git版本管理
* 同上，还可以从前端支持国际化
* 经过编译后的前端对服务器的压力会很小。
* 模板部分为静态资源，利于缓存，特别是可以在CDN有效部署
* 模板部分在客户端绑定数据，减轻了服务器端的负担，相当于增加的后台吞吐能力
* 而后端也可以考虑融合共存或转型成mongo,postgreSQL,mySQL等数据库
* 方便使用测试数据带入做单元测试
* 服务端生成纯数据，响应的可缓存性提高
* NORADE 对 JSONP 的支持可以是数据服务供不特定DNS的前端静态文件网站提供后台数据服务支持，并能形成 rest API。

后端noradle能力支持要求
----------------------

比如采用 angular + noradle(pure data service) 模式, noradle 提供以下能力:

* 处理 post json request data
* 生成 get json resultsets
* 提供 JSONP 服务的能力 (为web前端提供跨域的支撑能力) (暂时还不支持)
* REST URL patten (这个需要新设计一个sugar支持模块)

瘦应用服务器计划
----------------

principles
1. never deploy application/business logic or software unit to app server
2. never process application/business data or payload in app server
3. only do request/response switch/relay in app server
4. database should process data only or do as original server
5. most work should be done in client side


使用 websocket/dnode 实现前后端通信
===================================

使用 http 进行前后端通信存在以下缺点：

1. 发送大量额外的无用的 http 头部信息
2. 创建 TCP 的延时
3. 不能进行消息推送

使用 websocket 后，上述问题将得到解决，webapp 性能会得到进一步提升。

event push to browser/client
-----------------------------

If oracle can push event (data change , AQ message, dbms event),
we can develop very inspiring applications like below:

1. 实时组队编辑。大家可以同时编辑一个文档，可以实时看到别人都在改哪些部分。
2. 自动任务列表台。比如管理员需要处理的审批列表可以自动推送到审核员的主任务界面上。
3. 实时的 BBS，当论坛有新消息时，自动推送。
4. 实时访问日志，实时错误日志

架构设想：

1. 利用 noradle repeated NDBC 来捕获新消息
2. 消息的格式就是 resultsets, 可转换成 javascript data
3. 一些消息可以使用 javascript 发送给其他的关联系统(比如说短信发送代理)
4. nodeJS 端可以都有那些浏览器会话注册的哪类消息，受到的消息可以通过 websocket 发送甚至广播给浏览器端




