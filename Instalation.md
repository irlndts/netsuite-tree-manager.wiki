## How to Install

First of all, application is written on Ubuntu/Linux OS. If you want to deploy it on CentOS or somewhere else please be ready to correct some build scripts.

1  Okay, first of all be sure that MySQL is installed. If not, install it:

`sudo apt-get install mysql-server`

2 create database netsuite_tree_manager:

`mysql> create database netsuite_tree_manager;`

3 set up a mysql user for the database

`GRANT ALL PRIVILEGES ON netsuite_tree_manager.* TO LOGIN@localhost identified by 'PASSWORD' with grant option;`

4 get the project from github or untar the archive 

`git clone https://github.com/irlndts/netsuite-tree-manager.git` /your-path/

5 run the installation script by sudo (because it will install some libs) with db_login and db_password

`cd /your-path/`

`sudo ./build/install_application.pl`

6 run the db installation script 

`sudo ./build/install_bd.pl LOGIN PASSWORD`

7 run tests

`perl t/classes_nodedbix_schema.t`

8 run the application

`cd ./be/`

`starman --port 80 main.psgi --daemonize --pid /var/run/tree_manager.pid`

9 check that it's working

`curl localhost:80`
 
10 be sure, that db login and password are corrected in conf/config.yaml file!
 