background
============

reason for SQL resultsets
-------------------------
NORADLE 已经有了绑定数据输出 html/xml 页面的简洁 API，
但是web应用发展的趋势是服务端只提供数据和处理数据，
和UI相关的逻辑都放到浏览器端处理，
同时，浏览器外的客户端包括服务器程序也会需要web数据服务，
因此，NORADLE 需要提供专门的数据输出服务，
可以调用简洁的API将 SQL result set 输出。

features
---------
* print sys_refcursor(sql query) result sets to compact raw format with metadata
* in server(noradle node http handler), client(browser), convert resultsets to javascript with meta data
* raw format is human readable, and reliable section/record/column separated, and very compact
* parent/child table data can print multiple resultsets with meta data about their relation, noradle parse can join then as hierachical data
* noradle can recognize restful URL, mapping to plsql package/procedure, put parameters for r.getx to retrieve
* for restful request, trim parse js object to object array or single object as restful service required
* can assign any consolidate supported template with parsed result data, do server-side render
* support ajax/jsonp based request both
* enhance browser-side parsing by providing support base/jQuery/angular files, support AMD loading

technique
==========

print sys_refcursor
-------------------

要将一个 SQL query 的结果输出，只要调用 rs.print(name, sys_refcursor) 或 rs.print(sys_refcursor)。

resultsets 支持的数据结构的概览
-----------------------------
* meta/data
* 安全分隔符
* 安全注释
* 多个 result set 共存
* 多个 result set 形成层次数据
* 进一步形成不限层级数据
* 支持指定哪个字段为 key，输出 object 代替 array

meta data
----------
NORADLE 数据输出服务不仅仅是输出数据本身，
也同时输出数据的 meta data，
该 meta data 来自于 dbms_sql 对 sys_refcursor 中 SQL query 的字段分析，
包括了各个字段的名称和类型。

safe resultsets format
-----------------

### 安全的分隔符选择

输出 result sets 时，使用什么字符或字符代表行分割和列分割非常重要。
考虑到不能是输出中字段名称、类型名称、数据记录字段值中出现的。
同时又要在文本编辑器、excel等表格编辑器中直接查看。
因此选择一个不可见字符加标准的换行符和加标准的逗号作为记录分割符(也是换行符)和字段分隔符。
这样响应结果既能分割安全，又不影响直接查看。具体如下：

* "\x1E\n" 记录分隔符   代表原来的行分割
* "\x1F", 单元分隔符   代表原来的都好列分隔符

### 数据类型的直接转换

对于结果集各字段的输出值根据对应字段类型，
在 javascript 客户端还原为源类型。
目前看，主要就是数字类型的，
如果是整型，使用 parseInt，
如果是小数，使用 parseFloat。
对于字段类型为 number,binary_float,binary_double的数据项，
parse 时直接使用 parseFloat 转换成 javascript number 类型。

各个类型对应的类型代码如下，可查看 rss.name.attrs[n].dataType.
```
varchar2 1
number(int) 2
date 12
char 96
binary_float 100
binary_double 101
raw 23
```


scalar variables
-----------------

可以通过 open c for select p1 as n1, p2 as n2, .... from dual;
然后将其带入 rs.print(c) 来输出 scalar 数据，并为每项数据命名。

hierachical data print
----------------------

example
------------

1) print with default name

* $DATA if not in REST url request
* $OBJECTS if a REST url for object collection
* $OBJECT if a REST url for single object

```plsql
create or replace package body team_player_h is

	procedure query is
		cur sys_refcursor;
	begin
		open cur for
			select a.* from team_player_t a where a.tid = r.getn('i$team');
		rs.print(cur);
	end;
...
end team_player_h;
```

2) more complex example

* use rs.print(name, sys_refcursor) to name each SQL query result set
* print multiple SQL query result sets with each name
* print scalar variable/value by "select from dual" as sys_refcursor
* call rs.use_remarks and print line start with "#" as comment, that will be bypassed for parse
* call any cache API like "h.etag_md5_on" to enable response cache to improve performance

```javascript
create or replace package body db_src_b is

	procedure example is
		cur sys_refcursor;
		v1  varchar2(50) := 'psp.web';
		v2  number := 123456;
		v3  date := date '1976-10-26';
	begin
		h.etag_md5_on;
		rs.use_remarks;
		h.line('# a stardard psp.web result sets example page');
		h.line('# It can be used in browser or NodeJS');
		h.line('# You can use some standard parser or write your own ' ||
					 'parsers to convert the raw resultsets to javascript data object');
		h.line('# see PL/SQL source at ' || r.dir_full || '/src_b.proc/' || r.prog);
	
		open cur for
			select a.object_name, a.subobject_name, a.object_type, a.created
				from user_objects a
			 where rownum <= r.getn('limit', 8);
		rs.print('objects', cur);
	
		open cur for
			select v1 as name, v2 as val, v3 as ctime, r.getc('param1') p1, r.getc('param2') p2, r.getc('__parse') pnull
				from dual;
		rs.print('namevals', cur);
	end;

end db_src_b;
```

raw output
```text
# a stardard psp.web result sets example page
# It can be used in browser or NodeJS
# You can use some standard parser or write your own parsers to convert the raw resultsets to javascript data object
# see PL/SQL source at http://localhost:8889/demo1//src_b.proc/db_src_b.example

[objects]
OBJECT_NAME:1,SUBOBJECT_NAME:1,OBJECT_TYPE:1,CREATED:12
TOOL,,TYPE,2015-04-20 16:38:39
TOOL2,,TYPE,2015-04-20 16:38:39
TERM_T,,TABLE,2015-04-20 16:38:45
USER_T,,TABLE,2015-04-20 16:38:45
EMP_T,,TABLE,2015-04-20 16:38:46
PASSWD_HIS_T,,TABLE,2015-04-20 16:38:46
PK_TERM,,INDEX,2015-04-20 16:39:46
PK_USER,,INDEX,2015-04-20 16:39:46

[namevals]
NAME:1,VAL:2,CTIME:12,P1:1,P2:1,PNULL:1
psp.web,123456,1976-10-26 00:00:00,,,
```

converted javascript object graph:
```
{ objects: 
   { name: 'objects',
     attrs: 
      [ { name: 'object_name', dataType: 1 },
        { name: 'subobject_name', dataType: 1 },
        { name: 'object_type', dataType: 1 },
        { name: 'created', dataType: 12 } ],
     rows: 
      [ { object_name: 'TOOL',
          subobject_name: '',
          object_type: 'TYPE',
          created: '2015-04-20 16:38:39' },
        { object_name: 'TOOL2',
          subobject_name: '',
          object_type: 'TYPE',
          created: '2015-04-20 16:38:39' },
        { object_name: 'TERM_T',
          subobject_name: '',
          object_type: 'TABLE',
          created: '2015-04-20 16:38:45' },
        { object_name: 'USER_T',
          subobject_name: '',
          object_type: 'TABLE',
          created: '2015-04-20 16:38:45' },
        { object_name: 'EMP_T',
          subobject_name: '',
          object_type: 'TABLE',
          created: '2015-04-20 16:38:46' },
        { object_name: 'PASSWD_HIS_T',
          subobject_name: '',
          object_type: 'TABLE',
          created: '2015-04-20 16:38:46' },
        { object_name: 'PK_TERM',
          subobject_name: '',
          object_type: 'INDEX',
          created: '2015-04-20 16:39:46' },
        { object_name: 'PK_USER',
          subobject_name: '',
          object_type: 'INDEX',
          created: '2015-04-20 16:39:46' } ] },
  namevals: 
   { name: 'namevals',
     attrs: 
      [ { name: 'name', dataType: 1 },
        { name: 'val', dataType: 2 },
        { name: 'ctime', dataType: 12 },
        { name: 'p1', dataType: 1 },
        { name: 'p2', dataType: 1 },
        { name: 'pnull', dataType: 1 } ],
     rows: 
      [ { name: 'psp.web',
          val: 123456,
          ctime: '1976-10-26 00:00:00',
          p1: '',
          p2: '',
          pnull: '' } ] } }
```

总体知识
===============

提纲
-----------
* rs.print 会自动设定 Content-Type: text/resultsets。
* 请求有 callback 参数会被自动认定为 JSONP 请求，servlet自己制定 callback 同样是 JSONP请求。
* 对于非JSONP，客户端 accept: text/resultsets 的服务端原样返回不做转换
* 对于 JSONP，url 参数带有 useraw 的服务端返回 callback(原样内容)，不做转换
* 使用了 ng-resultsets-converter 模块后，JSON/JSONP请求都自动设定在客户端而不再服务端做转换
* 来自 rest 服务(看请求参数，)的请求，无论在服务端还是客户端转换，都要提取 $DATA.rows 值
* data.$OBJECTS 返回对象数组，data.$OBJECT返回单个对象，其他情况下返回完整的 resultsets。
* 对于父子表，需要手工指定子表名称和配置

如何触发 convert JSON
---------------------
首先只要使用了 rs.print 都会自动设定 Content-Type: text/resultsets。
开发人员不用在手动指定了。

如何判断是通过JSONP访问
----------------------
对于有 callback 参数的请求，自动认定为JSONP请求，
直接调用 h.convert_json(callback) 指定回调函数名称的也按照 JSONP 格式响应。

1. 请求参数callback，path?callback=xxx
2. servlet指定，调用 h.convert_json(callback)

如何判断客户端具有RAW响应解析能力，它只要原始格式数据
-------------------------------------------------
对于没有  callback 参数的请求，
如果 request header accept: text/resultsets 那么代表客户端希望原始格式。
否则都认为希望转换。理由：
1. 传统的 consumer 都希望 JSON 数据
2. 除非客户端指定要 text/resultsets。
如果客户端有自行转换能力，则显示请求 text/resultsets，
否则一律自动转换成 JSON/JSONP/futher(xml,yaml,template) 等等。

对于有 callback 的请求，认定为按JSONP响应，
如果 query string 中包含 useraw 参数，则以 RAW 格式响应，
但是对其中不可见的换行符转换为 "\n" 字符串来符合 javascript 代码对含有换行的字符串的源文件格式要求。
如果没有 useraw 参数，则响应内容为 callback(converted_json_data) 格式。

原样返回 text/resultsets 由客户端处理
-----------------------------------
为了减轻node服务进程的CPU处理工作量，
尽量使得 node 服务只做最基本的协议转接通道，
专门用于请求响应的转发，尽量少干预应用的 workload。
希望能够提供 RAW 转换器，并提供 jQuery/Angular 中的自动拦截器。

noradle.handlerHTTP 提供了 RSParser.js 和 ng-resultsets-converter.js 两个文件，
路径分别为 "/_/js/RSParser.js" 和 "/_/js/ng-resultsets-converter.js"，
两个文件分别为基本的原始数据解析器，和 angularjs http interceptor。
两个文件既可以直接按顺序引用，也可以使用 AMD/requirejs 方式加载。
HTML5 webapp 页面引用后，可以自行使用 rsParse(raw) 解析，
在 angular.js 应用中，通过 "ng-resultsets-converter.js" $http 拦截器，
可以直接获取到解析后的数据。

集成 REST 服务
=============


设计将 REST 服务映射到存储过程，并很好地支持 convention over configuration。此举在于可以更好的利用各种客户端框架特别是浏览器端JS库中对消费 REST 服务的良好支持，使得开发工作更轻松简单。

URL 解析
-------------

REST URL patten 参考：http://rest.elkstein.org/2008/02/what-is-rest.html。

如 angular 等服务都提供了非常方便的消费 REST 服务的方法，
如何将 REST url 映射到 noradle servlet 需要特别的设计。
RaqBase 对 url 的分析要做出改变。

* /team/:tid/member/:mid
* post /team/:tid/member, will create a new member
* put /team/:tid/member/:mid will create new one with :mid or replace it

当 noradle 发现 pathname dir 后面第一部分，本来应该为 plsql unit(package,procedure) name
不是以 "_x"(下划线+单个字符)结束，就认为个名称不是直接映射到 plsql unit name 上，
而是一个 REST url，将按照 "/object_type/:object_id/subobject_type/:subobject_id 的格式认定，
并且将其映射到名称为 "otype_subotype_h" 的 package 上，并执行其中 action 过程,
最终也就是 otype_subotype_h.action，该过程再根据 method 等其他线索判断具体做什么那类处理。

REST 希望对象数组和单个对象
---------------------------
angular $resource 希望得到 resultsets 的主数据的 rows 作为响应，
如何识别是否是 $resource 服务的请求呢，
noradle 后台做 url 解析的时候，判断出事 REST 服务后，
进一步判断URL是针对collection(偶数段落)还是single object(奇数段落)，
然后分别将结果集自动命名为 $OBJECTS 和 $OBJECT，
而不是REST url 的请求自动命名为 $DATA。
这样无论是服务器端解析还是浏览器端解析，
只要看解析完的数据的结果集名称是 $OBJECTS/$OBJECT/$DATA/自定义的，
就可以自动提取出最终需要的部分，如 object array 或者 single object，
从而满足如 angular.js $resource 服务的要求。

Todo & Plan
============

## jquery interceptor

## 响应数据支持带入模板后再返回客户端
* 本周实现了指示API的设计实现，h.convert_json_template(template,engine=>null)
* （计划）再规划input/output converter架构，实际支持基于consolidate(模板引擎汇合器)的转换 
