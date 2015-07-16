make & use connection
=================================

just use, no code to manager a connection pool, no retry code to reconnect a lost dispatcher.

no currency related code required
==================================

server(dispatcher) determine how many request a connected client can simultaneous make?
And the limit can be tuned automatically by dispatcher or by manual console online setting.

simple parameter
==================

just transfer name-value pairs to noradle servlet,
use r.is_null(name), r.getc, r.getn, r.getd, r.gets to got the named value or array of values,
no data type setting code required.

JSON input
==================

noradle can convert JSON input to name-value pair, all r.getx API can be used to fetch the named value(s).

or under oracle12c, noradle can put JSON as rb.blob_entity, you can use oracle12c's JSON API to process the data.

sql result sets to javascript data
=====================================================

convert sql result sets to javascript object or JSON, hierachical data synthesis supported