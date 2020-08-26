# 8/23/2020 - Localhost to Digital Ocean
Due to house move, we need to migrate everything that is hosted locally to remote hosting. All of the big items will have to be moved.

## c0d3.com
* ~~Acquire a new DO server.~~
* ~~[Install Postgres on new machine](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04)~~
  * ~~Create new user (`CREATE USER john WITH PASSWORD '0aoAOUE';` )~~
  * ~~Create database (`createdb c0d3_testing`)~~
* ~~[Postgres should allow remote connections](https://dba.stackexchange.com/questions/83984/connect-to-postgresql-server-fatal-no-pg-hba-conf-entry-for-host): Modify file in `/etc/postgresql/12/main/postgresql.conf`.~~
* ~~Restart Postgres: `service postgresql restart`~~
* ~~Postgres DB Dump c0d3 data (in old machine) - `pg_dump c0d3_prod > ~/aug23-2020-c0d3_prod.sql`~~
* ~~Xfer dump to new machine: `scp aug23-2020-c0d3_prod.sql postgres@new-ip:~/`~~
* ~~Postgres DB Import c0d3 db into new machine - `psql c0d3_testing < aug23-2020-c0d3_prod.sql -U c0d3_admin --password`~~
* ~~[switch databases on vercel](https://vercel.com/)~~
* ~~Testing - create new account on new c0d3.com and the old c0d3.com website did not reflect the new account, proving that the new c0d3.com is using the new database~~

## chat.c0d3.com
* ~~[Upgrade Mattermost (old server)](https://docs.mattermost.com/administration/upgrade.html)~~
* ~~DB Dump of mattermost chat server~~
* ~~[Install Mattermost (new server)](https://docs.mattermost.com/install/install-ubuntu-1804.html#installing-mattermost-server)~~
* ~~DB Populate mattermost chat postgres to new db~~
* ~~Setup loadbalancer myProxy (old computer) to point to new server~~
* ~~Make sure old and new configurations matches~~
* ~~Plugin Setup~~
* ~~Make sure access tokens (for chatroom updates) work~~

## Other apps
* ~~Install [myProxy](https://github.com/garageScript/myProxy/) into new server.~~
* ~~DNS mapping to new server~~
* ~~Migrate existing apps to new server~~

# Helpful commands
## Postgres
* Change user password `ALTER USER user_name WITH PASSWORD 'new_password';`
* Create database `CREATE DATABASE dbname OWNER rolename;`