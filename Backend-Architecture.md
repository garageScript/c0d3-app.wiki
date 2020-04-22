# Overview
When a request comes into the backend, it goes to `pages/api/graphql.ts`. 

# Data Sources
* [Signup] -> User
* [Signin] -> User
* Session -> User 
* User should have submissions (only ids), lessonStatus (only ids)
* Lessons should have Challenges

# Old Code
* [Queries](https://git.c0d3.com/song/c0d3/-/blob/master/Server/graphql/queries.js)
* [Mutations](https://git.c0d3.com/song/c0d3/-/blob/master/Server/graphql/mutations.js)
* [db setup](https://git.c0d3.com/song/c0d3/-/blob/master/Server/dbload.js)