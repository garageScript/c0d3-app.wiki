# Introduction

This page serves as a list of code samples to help you navigate certain concepts. When a pull request introduces a new concept, add it to this list!

# Test
* Mocking - sometimes you may not want libraries to be run during your tests. To auto mock out libraries, you just have to put the `module-name.js` into the `__mocks__` folder. [code sample for auto mocking](https://github.com/garageScript/c0d3-app/pull/1244).

# Database
## Prisma
[Prisma Docs](https://www.prisma.io/docs/concepts/components/prisma-migrate)
* If you want to create, update, or destroy a table, here are the steps:
    * Edit `prisma.schema` file
    * Run `prisma migrate dev` on the terminal.
    * [Sample PR](https://github.com/garageScript/c0d3-app/pull/1346) for adding a table, [Sample PR](https://github.com/garageScript/c0d3-app/pull/960) for updating a table

## Postgres
* Dump (backups): `pg_dump -h hostIP databaseName > ~/feb28-2022-c0d3_prod.sql`
* Connect: `psql -U dbuser -h hostIP databaseName`

## Sequelize

**Promise.all vs Includes** - 
When implementing [`session query`](https://github.com/garageScript/c0d3-app/pull/159/files), we had to decide between:
* (40ms) [using `Promise.all(....)` for 3 queries](https://user-images.githubusercontent.com/686933/80263911-0dc47400-8647-11ea-83aa-1122435620b8.png)
* (60ms) [using 3 sequential queries](https://user-images.githubusercontent.com/686933/80263912-0ef5a100-8647-11ea-98b3-7a6b531d3957.png)
* (138ms) [using 1 query](https://user-images.githubusercontent.com/686933/80263913-0f8e3780-8647-11ea-8c2e-771ef9d216dc.png)

We all thought using 1 queries would be the fastest, so it turned out to be the slowest.


