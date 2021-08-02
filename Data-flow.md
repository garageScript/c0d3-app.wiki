# Data flow 
_understanding were all the data is coming from and how it moves through through the C0D3.com app_

## The Data
- **Lesson Material** - currently hosted on notion.io docs \*Also have unlinked [mdx versions](https://github.com/garageScript/c0d3-app/issues/555#issuecomment-855799622)
- **Lessons** - metadata for each lesson (js0, js1 , js2 ...)
- **Challenges** - the instructions for each challenge (ie js0/problem 1)
- **Submissions** - users answers to challenge questions with status (open/passed/needMoreWork,overwritten)
- **Comment** - a message connected to a submission review
- **User** - user identification information (name, id, email, ect)
- **UserLesson** - track when user passed lesson and star status
- **Star** - tracks stars given to mentors by students
- **Session** - User, submissions, lessonStatus (UserLesson)
- **Alerts** - admin added notification messages for all users

## Sources

We currently have two sources of data in the code app. One is the github repo with all the mdx document pages and the other is the database with all the user submitted data. Below is a rough breakdown of all the layers of abstraction along the way.

1) **[Github repo](https://github.com/garageScript/c0d3-app/tree/master/pages/docs)**  <- stores all full page lesson docs and extra learning docs (along with all the app source code)
    - [MDX](https://mdxjs.com/) - An extension to markdown that allows react jsx components to be embedded in markdown documents
       - [@mdx-js/loader](https://www.npmjs.com/package/@mdx-js/loader) - webpack plugin that converts mdx to jsx pages at build time

2) **[PostgreSQL Database](https://www.postgresql.org/)** - Stores all user generated data, lesson material and challenge material
   - [Digitalocean](https://www.digitalocean.com/) - hosts all our docker images
     - [Docker](https://www.docker.com/) -  lightweight, portable, self-sufficient container
       - [caprover](https://caprover.com/) - manages our docker containers
          - [Prisma](https://www.prisma.io/) - ORM (Object–relational mapping) package for node/typescript apps
            - [schema.prisma](https://github.com/garageScript/c0d3-app/blob/604cc0fabfffeb55b318d00088de540e5f53d63f/prisma/schema.prisma) - prisma generated source of truth for all database stored data
               - [graphQL](https://graphql.org/) - Query Language used to access the database data
                 - [apollo graphql](https://www.apollographql.com/) - the library we use to implement server/frontend graphQL api
                   - [Reslovers](https://github.com/garageScript/c0d3-app/tree/master/graphql/queryResolvers) - source of all the queries/mutations
                   - [typedefs](https://github.com/garageScript/c0d3-app/blob/604cc0fabfffeb55b318d00088de540e5f53d63f/graphql/typeDefs.ts)  - source of graphql type contracts \*Must keep in sync with prisma schema file
                     - [graphql-code-generator](https://www.graphql-code-generator.com/) - CLI tool to generate typescript types from graphql scheme
                        - [graphql/index.tsx](https://github.com/garageScript/c0d3-app/blob/master/graphql/index.tsx) - outputs from codegen

---

## Routes



Below is a heavily abbreviated / sudo code version of each page. Mostly highlighting the data that is being accessed via global context providers.

**Key:** `<ComponentName {propName} />  providerValue <~ providerName(action)`

---
### _app.tsx
Base for all routes, Next.js first loads this file then injects the page routes into that component tree. \*sub route do not directly share data IE: `/curriculum` and `/curriculum/[lesson]` are not related data wise.


```js
<ApolloProvider> // all query and mutation hooks use this provider
  <MDXProvider> // provides all MDX pages with defined jsx components
    <ContextProvider> // provides session & setContext
       <Component>  // Entry point of all other route page components
```
---

### /curriculum
_ISR 300 second Props: **lessons**, **alerts** - <~Apollo(getApp)_
<br> \*Only page with [Apollo persist activated](https://github.com/garageScript/c0d3-app/blob/9c91c98fb2d7f4e1a6f72de3976d4fd0a7b3a278/helpers/apolloClient.ts#L17), meaning it will check localstorage first before using network for graphql queries 

```jsx
<Page {lesson} {alerts} /> session <~Apollo(getSession)
  <Layout {title} />
    <AppNav /> session <~Apollo(getApp)
    lesson.map(<LessonCard {lesson} /> submissions <~Apollo(GET_SUBMISSIONS, lesson.id))
```
---

### /curriculum/[lesson]

```jsx
<Page />` **lessons, session, alerts**<~Apollo(getApp) [LOADING SPINNER]
  session ~> GlobalContext
  <Layout {title} />
    <AppNav /> **session** <~ Apollo(getApp)
    <LessonTitleCard {lesson} />
    <Alerts {alerts}/>
    <ChallengeMaterial {lesson} {session} />
       ↳~~> Apollo(useAddCommentMutation)
       <ChallengeQuestionCard {lesson} />
         <ChallengeQuestionCardDisplay {lesson}/> session <~ContextProvider, previousSubmissions <~Apollo(GetPreviousSubmissionsQuery) 
           ↳~~> Apollo(useAddCommentMutation)
           <Diffview {submission} />
           <ReviewStatus {submission} />
           <MdInput />
       <StarCard {lesson} {session}/> <~ Apollo(GET_LESSON_MENTORS, lesson.id) [LOADING SPINNER]
         ↳~~> Apollo(useSetStarMutation)
```
---



### Definitions

ISR (**I**ncremental **S**tatic **R**egeneration): Built once per provided revalidation time limit. Default is to server stale while rebuilding but can be set to wait for new build
