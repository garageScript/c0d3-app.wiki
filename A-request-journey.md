# Introduction

This document's goal is to help you understand the inner workings of the codebase by explaining what happens when a request is sent to https://c0d3.com. 

# Web app

Please start with the `c0d3.com` request, it is the most complete and has the most details. All subsequent request journeys are short high level descriptions

## [https://c0d3.com/](https://c0d3.com/)

**What happens when you type `https://c0d3.com` into your browser url bar and hit enter?**

1. When you type https://c0d3.com/ (notice how `www` is not in the url) in your browser and hit enter, DNS resolution will resolve to our [Digital Ocean](https://www.digitalocean.com/) application server, the same one that hosts our curriculum's demo apps. The request will be sent there
    * Our application server's [caprover application](https://github.com/garageScript/c0d3-app/wiki/Deploying-Apps-to-Our-CapRover-Server#proxied-by-caprover) has an nginx redirection (if you login to caprover, the redirection application is called **redirect-to-www**) to send back a `301` HTTP response code for https://www.c0d3.com.
2. Browser sends a request to https://www.c0d3.com (notice the `www` in the url). DNS resolution for this url will resolve to a server owned by [Vercel](https://vercel.com/), and the request will be sent to the vercel instance that hosts our application.
    * Take a look at our [nextjs config](https://github.com/garageScript/c0d3-app/blob/master/next.config.js). If a route is defined there, nextJS will immediately respond with those rules first.
    * For our example, vercel will send back HTML and assets from their CDN, which contains our landing page. Keep in mind, this page is static, which means during deployment the page is built and put into their CDN for faster response times.
3. When browser receives the index page, the first code that runs is [`_app.tsx`](https://github.com/garageScript/c0d3-app/blob/d0f01b0a8419b5b64d11ff7bddeeb6969346db16/pages/_app.tsx). This file is a container for every page. 
    * Sentry (used for our error monitoring) Posthog (used for our front end analytics), and Apollo (used for sending GraphQL requests) are initialized.
    * Since the index page is served by CDN and is client side rendered, `_app.tsx` will be running on the browser so it is run on the client side. This is important because if you track down the Apollo setup helper function, [`useApollo`](https://github.com/garageScript/c0d3-app/blob/master/pages/_app.tsx#L24), you will see that it [needs to account for server side generated (SSG), server side rendered (SSR), as well as client side rendered pages](https://github.com/garageScript/c0d3-app/blob/d0f01b0a8419b5b64d11ff7bddeeb6969346db16/helpers/apolloClient.ts#L82) (which is the case for our current example).
      * Pages that have [`getServerSideProps`](https://github.com/garageScript/c0d3-app/blob/8cd6ca101d2a85f580f9d3a245702886276535fc/pages/discord/success.tsx#L176) function defined are server side rendered, so `_app.tsx` would run on the server side. 
4. After running `_app.tsx`, the browser renders the [index page](https://github.com/garageScript/c0d3-app/blob/d0f01b0a8419b5b64d11ff7bddeeb6969346db16/pages/index.tsx) component. The first thing it does is to try to predict user login status by [checking localstorage](https://github.com/garageScript/c0d3-app/blob/d0f01b0a8419b5b64d11ff7bddeeb6969346db16/pages/index.tsx#L11). 
    * This is done to have a faster loading page. Alternatives were to send request to check for login status (slow), or server side render (then we can't use cdn)
    * If user is not logged in, the landing page is rendered. 
5. Let's assume the user is logged in, in that case the [curriculum page is rendered](https://github.com/garageScript/c0d3-app/blob/d0f01b0a8419b5b64d11ff7bddeeb6969346db16/pages/curriculum.tsx). Keep in mind we are using client side routing so this page change does not result the browser to send a new request to `/curriculum`.
    * `/curriculum` page has a [getStaticProps](https://github.com/garageScript/c0d3-app/blob/d0f01b0a8419b5b64d11ff7bddeeb6969346db16/pages/curriculum.tsx#L160), which means the page is getting server side generated (SSG) by vercel and then uploaded to their CDN [every five minutes](https://github.com/garageScript/c0d3-app/blob/d0f01b0a8419b5b64d11ff7bddeeb6969346db16/pages/curriculum.tsx#L171). [More info with NextJS documentation](https://nextjs.org/docs/basic-features/data-fetching/get-static-props).
      * We choose to do this because lesson content and challenges do not change often so it did not make sense for every user to send a request to fetch an additional request to get lesson and challenge descriptions on every page load. Instead, we build this page once every 5 minutes and push to the CDN so every user will get the lesson and challenge data along with the page. 
    * Since `_app.tsx` already ran when loading the index page, it does not run again.
6. As the curriculum page loads, a graphql request [is sent to the server](https://github.com/garageScript/c0d3-app/blob/master/pages/curriculum.tsx#L99) by calling `useGetSessionQuery`.
    * The `useGetSessionQuery` is autogenerated by [graphql code generator](https://www.graphql-code-generator.com/) by running [`yarn generate`](https://github.com/garageScript/c0d3-app/blob/master/package.json#L22). 
      * The reason why we use code generator is because it is tedious to write out our [graphql front end queries](https://github.com/garageScript/c0d3-app/blob/master/graphql/queries/getSession.ts#L4) and then write out the types (for typescript) for it. Codegen will take our queries and autogenerate hooks and typescript types.
    * [This query](https://github.com/garageScript/c0d3-app/blob/master/graphql/queries/getSession.ts#L4) request is sent to the server.
7. When server receives the graphql query at `/api/graphql`, which is handled by [`/pages/api/graphql.ts`](https://github.com/garageScript/c0d3-app/blob/master/pages/api/graphql.ts)
    * The request object goes through [a few middlewares](https://github.com/garageScript/c0d3-app/blob/master/pages/api/graphql.ts#L24), which gives you logging functions like [`req.warn`](https://github.com/garageScript/c0d3-app/blob/master/helpers/middleware/logger.ts#L45) and user info with [`req.user`](https://github.com/garageScript/c0d3-app/blob/master/helpers/middleware/user.ts#L15)
8. The request continues to the [session query resolver](https://github.com/garageScript/c0d3-app/blob/master/graphql/queryResolvers/session.ts#L10), which queries our database [using prisma](https://www.prisma.io/) and returns the data to the browser.
    * We use prisma for our database queries so we don't have to write SQL and typescript types manually. For example, if we were [to get the stars](https://github.com/garageScript/c0d3-app/blob/master/graphql/queryResolvers/session.ts#L23) using SQL, it would look something like `SELECT * FROM USERS WHERE .... INNER JOIN ... `, which is complicated! Prisma allows us to query our database easily using JavaScript syntax and then generates optimized SQL for us along with types for typescript.
9. The browser continues to render the curriculum page and renders [`LessonCard`](https://github.com/garageScript/c0d3-app/blob/master/pages/curriculum.tsx#L158) components for each lesson. For each card, if the user has passed a lesson a request would be sent to [retrieve the submissions for the lesson](https://github.com/garageScript/c0d3-app/blob/master/components/LessonCard.tsx#L35).
10. The request goes to `/api/graphql` (mentioned above) and makes its way to [submissions resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/submissionController.ts#L103), where Prisma is used to query the submissions for the given lesson.

Done! Page is now completely loaded!

## Sign In
1. User clicks [sign in](https://github.com/garageScript/c0d3-app/blob/7461a30e6613470150edf662ade1a6a89bad8173/pages/login.tsx#L135) on the client side
2. The request eventually arrives at the [graphql resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/authController.ts#L54), which either throws an error or sets the `session` cookie and returns the user information.
3. When the client side receives the response, it [sets the corresponding errors](https://github.com/garageScript/c0d3-app/blob/7461a30e6613470150edf662ade1a6a89bad8173/pages/login.tsx#L130) if there are errors. If not, the [`localStorage` is updated and user redirected to `/curriculum`](https://github.com/garageScript/c0d3-app/blob/7461a30e6613470150edf662ade1a6a89bad8173/pages/login.tsx#L118).

## Sign Up
1. User clicks [sign up](https://github.com/garageScript/c0d3-app/blob/4b140cb4926a4c92ffcbc782a972e44b64185fc2/pages/signup.tsx#L161) on the client side
2. A request eventually arrives at the [graphql resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/authController.ts#L103), which either throws an error or returns the user information.
3. When the client side receives the response, it [sets the corresponding errors](https://github.com/garageScript/c0d3-app/blob/4b140cb4926a4c92ffcbc782a972e44b64185fc2/pages/signup.tsx#L178) if there are errors. If not, the [user shown the signup success component](https://github.com/garageScript/c0d3-app/blob/4b140cb4926a4c92ffcbc782a972e44b64185fc2/pages/signup.tsx#L206).
4. The signup success component prompts user to [set their password](https://github.com/garageScript/c0d3-app/blob/4b140cb4926a4c92ffcbc782a972e44b64185fc2/pages/confirm/%5Btoken%5D.tsx#L38).
5. When the user types their password and hits submit, a request goes to graphql resolver, which would either throw error or [sets the user cookie](https://github.com/garageScript/c0d3-app/blob/4b140cb4926a4c92ffcbc782a972e44b64185fc2/helpers/controllers/passwordController.ts#L101) and returns a success message.
6. Once successful, user is shown a [success message](https://github.com/garageScript/c0d3-app/blob/master/pages/confirm/%5Btoken%5D.tsx#L20) with a button to continue to the curriculum page.

# CLI

Keep in mind the CLI is in a [different repo](https://github.com/garageScript/c0d3-cli)!

## c0d3 login

What happens when you type `c0d3 login` into the terminal to login?

1. You are [prompted for your c0d3 credentials](https://github.com/garageScript/c0d3-cli/blob/master/src/commands/login.ts#L10).
2. [A graphql request is sent](https://github.com/garageScript/c0d3-cli/blob/d5f2f4a23e281e8bfaa03c8f3f021b44443a44af/src/util/credentials.ts#L38) to www.c0d3.com/api/graphql with [a login mutation](https://github.com/garageScript/c0d3-cli/blob/d5f2f4a23e281e8bfaa03c8f3f021b44443a44af/src/graphql.ts#L21). 
3. The request goes through [the middlewares](https://github.com/garageScript/c0d3-app/blob/master/pages/api/graphql.ts#L26) first and then arrives at [the login mutation](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/authController.ts#L16).
    * In the login mutation, if the user does not have a cliToken, [one would be generated for the user](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/authController.ts#L48) and stored in the database.
4. When cli receives the response, the [token is written into `~/.c0d3/credentials.json`](https://github.com/garageScript/c0d3-cli/blob/d5f2f4a23e281e8bfaa03c8f3f021b44443a44af/src/util/credentials.ts#L72) 

## c0d3 submit

What happens when you type `c0d3 submit` into the terminal to submit your code? 

1. The CLI [gets the token](https://github.com/garageScript/c0d3-cli/blob/master/src/commands/submit.ts#L21) that is generated by the `c0d3 login` command, gets the `diff` between the current branch and `master` branch, prompts for `lesson and challenge`, and prompts for confirmation.
2. The CLI [sends a submission graphql request](https://github.com/garageScript/c0d3-cli/blob/master/src/commands/submit.ts#L30) to www.c0d3.com/api/graphql with a [create submission](https://github.com/garageScript/c0d3-cli/blob/master/src/graphql.ts#L28) mutation.
3. The request goes through [the middlewares](https://github.com/garageScript/c0d3-app/blob/master/pages/api/graphql.ts#L26) first and then arrives at [the createSubmission mutation](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/submissionController.ts#L17). 
    * In the `createSubmission` mutation resolver, a new submission will be created, if there's a [previous submission](https://github.com/garageScript/c0d3-app/blob/1a0c3ac48d3dd6d4a562874962c604f6a2b6532a/helpers/controllers/submissionController.ts#L52), its status will be updated to Overwritten.

# Other Resolvers

### [Alerts Resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/alertController.ts)

This resolver deals with adding and removing alerts for every user. Alerts have two different categories which are info and urgent which can only be added and removed by an admin [here](https://github.com/garageScript/c0d3-app/blob/master/pages/admin/alerts.tsx).

* `addAlert` deals with adding an alert so that when an alert is added, users can see that alert on their dashboard.

* `removeAlert` deals with removing an alert so users won't be able to see it on the dashboard anymore.

### [Admin Resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/adminController.ts)

This resolver handles with changing admin rights for users with `changeAdminRights`

### [Auth Resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/authController.ts)

This resolver handles with the login, signout, and signup of a user.

* `login` - Handles with logging in a user and updating the session.
* `logout` - Handles with logging out a user and destroying the session object.
* `signup` - Handles with signing up a user/creating a user with prisma.
* `isTokenValid` - Checks if CLI token is valid. Created because of issue highlighted [here](https://github.com/garageScript/c0d3-app/issues/1551).

### [Challenges Resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/challengesController.ts)

This resolver handles creating and updating a challenge on the [admin page](https://github.com/garageScript/c0d3-app/blob/master/components/admin/lessons/AdminLessonChallenges.tsx#L38)

* `createChallenge` - Creates a new challenge for a lesson.
* `updateChallenge` - Updates an existing challenge for a lesson.

### [Lessons Resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/lessonsController.ts)

This resolver handles creating and updating a lesson on the [admin page](https://github.com/garageScript/c0d3-app/blob/master/components/admin/lessons/AdminLessonInfo.tsx)

* `createLesson` - Creates a new lesson with its respective content.
* `updateLesson` - Updates an existing lesson and its content.

### [Password Resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/passwordController.ts)

This resolver deals with requesting and changing a user's password on the [forgot password page](https://github.com/garageScript/c0d3-app/blob/master/pages/forgotpassword.tsx)

* `reqPwReset` - Handles sending an email to a user requesting a password change.
* `changePw` - Handles with changing a user's password and updating it.

### [Stars Resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/starsController.ts)

This resolver handles the action of giving a star to a user. When a star is given, a message is also sent to the according Discord channel, notifying who gave a star and who had received a star.

* `setStar` - handles giving a star to a user and sending a message to the correct discord channel.

### [UserInfo Resolver](https://github.com/garageScript/c0d3-app/blob/master/helpers/controllers/userInfoController.ts)

This resolver handles retrieving user information to be displayed on the [profile page](https://github.com/garageScript/c0d3-app/blob/master/pages/profile/%5Busername%5D.tsx)

* `userInfo` -  returns user information such as username, stars received and given, etc.
