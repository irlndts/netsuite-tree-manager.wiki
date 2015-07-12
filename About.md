#NetSuite Tree Manager 

##Test project for NetSuite company. 

Purpose is to write a web based application that allows the user to view an existing, initially empty, tree and
add nodes to it. Tree nodes should be stored in the MySQL database.  The program should be able to 
read them from the database to display the tree, and add new nodes to the tree upon user request.  Each node 
should be identified by a unique node ID and have a parent P.

About installation check the link [Installation](https://github.com/irlndts/netsuite-tree-manager/wiki/Instalation)

## Introduction

There was a line that I can use any technologies which I prefer to surprise you, so I thought the project is a good way to study something knew about Perl. I decide to use **PCGI/Plack + Starman** as a base for the web-application. I used to DBI, but now I prefer **DBIx** (which is also new for me). You asked me a lot about OOP and I decide to use **Moose** to follow it.

Architecture of the application:
* **/**
* **/be** - serverside part with perl scripts and libraries 
* * **main.pcgi** - main part of application
* * **Classes**
* * * Node.pm - class for each node
* * * NodeDBIx.pm - class for db connection 
* **/static** - html-template to return it for response
* **/conf** - config for the application
* **/db** - .sql script to load the database
* **/t** - unit-tests

1. Application is PCGI/Plack framework written
2. OOP based on Moose library. I don't think it was necessary that time, but if is it a test, so why not?
3. DBIx is used just to insert and search queries, nothing special. 
4. Check the db/tree_database.sql - there is a trigger to set PID to each new record. Just to show you that I have some knowledges about sql-triggers.
5. I tried to write cmake-build script, but I'm new for it too. I wasn't sure I'll be on time with that, so I chose simple way with base scripts. You can find them at built/*. Next time I'll write cmake-script. 

## What if it's a real high-loaded application? next steps:

1. Let's use some cache systems like old MemCached or new Couchbase.
2. I'd love to use not templates but XSLT for web-pages.
3. Let's use Varnish! Why should we load application if we can show already loaded not changed page?
4. If it's many queries at the same time to the application we can use anyevent based twiggy web-server instead of starman
5. Logs! If application is highloaded I'd prefer to use facebook developed Thrift/Scribe protocol.

## Summing

Applications is really raw. If I have more time I'd love to make code cleaner, write more tests and load it by stress testing. But anyway, it works! And I tried some new ways for me to write perl code.

Working version of the application you can find here
[application](tree.magneticloft.com:8888)