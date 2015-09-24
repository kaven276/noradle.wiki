Welcome to the noradle wiki!

<style>p{text-indent:2em;line-height:1.5em;letter-spacing:2px;}</style>

prefix
===========

Noradle is for Node & Oracle integration,
with the aid of Node, to build a information system,
just write nearly all business logic in in PL/SQL store procedure code;
node, in front of oracle, provide access to oracle by HTTP,
and node javascript code can access oracle directly by noradle NDBC,
oracle plsql can send out message to node by repeated NDBC call.

The formal repository name is 'noradle',
**all-node-oracle** is just a synonym used for npm search and github search,
never `npm install all-node-oracle`.

see [noradle](https://github.com/kaven276/noradle) for latest version in github.

see [noradle](https://www.npmjs.com/package/noradle) for latest npm publishment in npm registry.

Overview
==========

1. psp.web. NodeJS act as http gateway to convert and pass http request data onto oracle PL/SQL procedure
and receive and transfer back what the PL/SQL produce.
2. call in db driver. Provide javascript API to access PL/SQL page and facilities to product result sets
and convert them into javascript objects.
3. call out facility as repeated call in listen for new messages.

see [Introduction](http://docs.noradle.com/introduction.html) for more intro.

see [Noradle's Goal](http://docs.noradle.com/NoradleGoal.html)(in chinese) to understand what noradle aim for.

see [Noradle meta introduction PPT](http://docs.noradle.com/noradle_meta_intro.pptx)(in chinese)
to understand thinking or noradle.

see [noradle-demo](https://github.com/kaven276/noradle-demo) for example app of noradle
or see ready demo server at http://unidialbook.com/demo.
All noradle features are shown in demo app.

introduction & features & advantages
=====================================

[A-brief-introduction-to-Noradle-(Chinese-Version)](./A-brief-introduction-to-Noradle-%28Chinese-Version%29)

[Noradle's three parts](./Noradle's-three-parts)

[innovative thinking](./innovative-thinking)

[最好的 app logic 容器，oracle database; The best app logic container oracle database.](./最好的-app-logic-容器，oracle-database;-The-best-app-logic-container----oracle-database.)

[technique stack](./technique-stack)

[history and future](history-and-future)

[ECO and in use APPs](./ECO-and-in-use-APPs)

application development
=======================

[overall of handlerHTTP](./handlerHTTP)

[oraReq control headers](oraReq-control-headers)

[html/xml service](http://docs.noradle.com/pg_concise_api.html)

[data service](./noradle-data-service)

[app mode](./app-mode)

[cookie,session,sso](./cookie,session,sso)

[caching](./caching)

noradle low level architecture
==============================

[The good of reverse connect to oracle database](./The-good-of-reverse-connect-to-oracle-database)

[UTL_TCP based node to oracle connectivity, noradle dispatcher architecture](./UTL_TCP-based-node-to-oracle-connectivity,-noradle-dispatcher-architecture)

[dispatcher architecture](./dispatcher-architecture)

[compare to websocket protocol](https://github.com/kaven276/noradle/wiki/compare-to-websocket-protocol)

[deployment and administration](deployment-and-administration)

[Robustness of NORADLE](./Robustness-of-NORADLE)

[The creative dispatcher architecture of NORADLE](./The-creative-dispatcher-architecture-of-NORADLE)



comparison with other techniques
=================================

### compare other oracle based techniques

[Why I didn't choose oracle native driver wrapper mode](./Why-I-didn't-choose-oracle-native-driver-wrapper-mode)

[compare to oracle's node oracledb](./compare-to-oracle's-node-oracledb)

### compare other application architectures

[vs other web tech](./vs-other-web-tech)