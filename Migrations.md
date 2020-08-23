# 8/23/2020 - Localhost to Digital Ocean
Due to house move, we need to migrate everything that is hosted locally to remote hosting. All of the big items will have to be moved.

## c0d3.com
* ~~Acquire a new DO server.~~
* Install Postgres on new machine
* DB Dump old postgres
* DB input into new machine

## chat.c0d3.com
* Install myProxy and make sure it works
* Install postgres
* Old Computer
  * Upgrade mattermost
  * DB dump of the mattermost chat server
* New Server
  * DB input of dump
  * Install mattermost
  * Setup chat2.c0d3.com with mattermost
    * make sure chat2.c0d3.com works
  * Point DNS chat.c0d3.com to new server