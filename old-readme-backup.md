

The work at Now
==========

  Sorry for long time of broken install scripts and demos.
I have just checked installation scripts and demos,
they are passed test for initial and overlap installation,
demo app work fine.

  But documentation may be somewhat old,
not sync with the very latest work.
See demo first, and I'm rushing to make a set of refreshed documentation.
But noradle is not a small utility project,
it's a full oracle-node-based server-side information system architecture,
it have a framework and library API.
Through it's more easy to develope/maintain a oracle-based information system,
complete and concise documentation require big effort.

Installation
===========================

### install on OS filesystem and ORACLE database

  Noradle will install two parts:

* one is node javascript code,
run on top of node,
`npm -g install noradle` is ok.
* the other is oracle schema units,
install/run on top of oracle database.
`cd oracle && sqlplus "/ as sysdba" @install.sql` will create supporting schema and its objects in oracle database.

see [Deployment](http://docs.noradle.com/deployment.html) for detailed info.

Prepare & New: dispatcher architecture


