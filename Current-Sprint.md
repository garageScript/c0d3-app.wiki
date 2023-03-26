Looking for previous sprints? [Click Here](https://github.com/garageScript/c0d3-app/wiki/Previous-Sprints) for sprints held before Dec 04, 2022

Hosting a sprint? [How to host a sprint](https://github.com/garageScript/c0d3-app/wiki/How-to-host-sprint-meetings)


# Data Structures sprint cycle

## Sprint [Aerowalk](https://www.quakeworld.nu/wiki/Aerowalk) - Mar 27 — Flacial

**General:**
- Updated 12 dependencies.

**Features:**
- [Add code highlighting for our challenges to improve their readability](https://github.com/garageScript/c0d3-app/pull/2840)
- [Create a helper that redirects users to the login page if they're unautheticated](https://github.com/garageScript/c0d3-app/pull/2818)

## Sprint [Beap](https://en.wikipedia.org/wiki/Beap) – Mar 19 — Sly

**General**:
- Updated **8** dependencies.

## Sprint [Weak Heap](https://en.wikipedia.org/wiki/Weak_heap) - Mar 12 - Harry

**General**:
- Updated 15 dependencies

## Sprint [Binary heap](https://en.wikipedia.org/wiki/Binary_heap) - Mar 5 – Flacial

**General**:
 - Updated 11 dependencies

## Sprint [Heap](https://en.wikipedia.org/wiki/Heap_(data_structure)) - Feb 26 – Sly

**General**:
 - Updated 15 dependencies

**Fixes:**
 - [Set GitHub CI node version to v16](https://github.com/garageScript/c0d3-app/pull/2772)
 - Setup swap memory on Freedomains.dev server to mitigate out of memory issues until we find a reliable solution.
 - Reverted: [Add next-auth middleware to protect pages](https://github.com/garageScript/c0d3-app/pull/2756) until next-auth middleware gets fixed upstream.

## Sprint [Red-Black Tree](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree) - Feb 19 – Harry

**General:**
- Updated 10 dependencies


## Sprint [Binary Search Tree](https://en.wikipedia.org/wiki/Binary_search_tree) - Feb 11 – Flacial

**General:**
- Updated 7 dependencies

**Fixes(c0d3-js5):**
- [Mismatch in the `login` resolver return type](https://github.com/garageScript/c0d3-js5/pull/13)


## Sprint [AVL Tree](https://en.wikipedia.org/wiki/AVL_tree) - Feb 5 – Sly

**General:**
- Updated 19 dependencies

**Fixes:**
- [Fix the c0d3 url in bot discord DMs](https://github.com/garageScript/c0d3-app/pull/2736)

**Features:**
- [Create editExerciseComment mutation and update some snapshots for tests](https://github.com/garageScript/c0d3-app/pull/2731)


## Sprint [Zipper](https://en.wikipedia.org/wiki/Zipper_(data_structure)) - Jan 29 - Harry

**General:**
- Updated 17 dependencies

**Features:**
- [Create linked accounts section](https://github.com/garageScript/c0d3-app/pull/2706)


## Sprint [Singly linked List](https://en.wikipedia.org/wiki/Linked_list) - Jan 22 – Flacial

**General:**
- Updated 11 dependencies.


## Sprint [Array List](https://en.wikipedia.org/wiki/Dynamic_array) - Jan 15 – Sly

**General:**
- Updated 11 dependencies.

**Fixes**:
- [Handle flagging an already flagged exercise](https://github.com/garageScript/c0d3-app/pull/2693)

**Features:**
- [Create password section in settings/user](https://github.com/garageScript/c0d3-app/pull/2681)
- [Allow using password inputs](https://github.com/garageScript/c0d3-app/pull/2673)


## Sprint [Doubly Linked List](https://en.wikipedia.org/wiki/Doubly_linked_list) - Jan 8 - Harry

**General**
- Updated 8 dependencies

**Content**
- [Fix typos in JS2](https://github.com/garageScript/c0d3-app/pull/2662)

**Features**
- [Created a resolver for updating user password](https://github.com/garageScript/c0d3-app/pull/2656)
- [Create removeExercise resolver](https://github.com/garageScript/c0d3-app/pull/2657)
- [Refactor rendering conditions and handle already used account error](https://github.com/garageScript/c0d3-app/pull/2663)
- [Replace deleteExercise with removeExercise resolver in the client](https://github.com/garageScript/c0d3-app/pull/2668)


## Sprint [Matrix](https://en.wikipedia.org/wiki/Matrix_(mathematics)) - Jan 1 - Flacial

**General**
- Updated 5 Dependencies

**Features**
- [Add database pooling using Pgbouncer](https://github.com/garageScript/c0d3-app/pull/2645)
Vercel is serverless, which means, our app with multiple instances of Prisma running at any time can cause all possible connections to the database to be occupied, leading to request failures.

The solution we implemented is to use a connection pooler called Pgbouncer to manage connections between the app and the database.

- [Make it possible for the backend to update the user info such as username or password](https://github.com/garageScript/c0d3-app/issues/2641)

**Fixes**
- [Prevent users from setting an already used username](https://github.com/garageScript/c0d3-app/pull/2651)
- [Update the Exercise model with the correct fields for a removed exercise](https://github.com/garageScript/c0d3-app/pull/2660)


## Sprint [Bitmap](https://en.wikipedia.org/wiki/Bitmap) - Dec 25 - Sly

### General
- Updated 13 dependencies.

### Fixes
- [Prevent Bootstrap from overriding our styles](https://github.com/garageScript/c0d3-app/pull/2640)

### Features
- [Add resolver for updating user names](https://github.com/garageScript/c0d3-app/pull/2642)
- [feat(WIP): Create part of User Settings page](https://github.com/garageScript/c0d3-app/pull/2633)
- [Change all headings font to Rubik](https://github.com/garageScript/c0d3-app/pull/2631)
- [Change init-preview-db workflow trigger to  pull_request_target](https://github.com/garageScript/c0d3-app/pull/2619)
- [Add functionality to the Basic Settings](https://github.com/garageScript/c0d3-app/pull/2644)


## Sprint [Bit-Array](https://en.wikipedia.org/wiki/Bit_array) - Dec 18 - Harry

### General
- Updated 11 dependencies

### Fixes
- [Incorrect message when there are no flagged exercise](https://github.com/garageScript/c0d3-app/pull/2607)
- [Fix flaky test snapshot](https://github.com/garageScript/c0d3-app/pull/2603)

### Features
- [Add removed column to the exercises table](https://github.com/garageScript/c0d3-app/pull/2614)
- [Bump TypeScript to v4.8](https://github.com/garageScript/c0d3-app/issues/2317)


## Sprint [Array](https://en.wikipedia.org/wiki/Array) - Dec 11 - Flacial

### General
- Updated ~20 Dependencies

### Features
- [Replace our authentication and authorization system with next-auth package](https://github.com/garageScript/c0d3-app/pull/2543)
- [Create ExerciesReportCard component](https://github.com/garageScript/c0d3-app/pull/2587)
- [student feature: Add the ability to report exercises](https://github.com/garageScript/c0d3-app/pull/2600)

### Fixes
- [Remove exercise deletion query info after an exercise is deleted](https://github.com/garageScript/c0d3-app/pull/2602)


--- 

# Goals?
* CLI
  * Have CLI check latest version against npm repository
  * Check for most common student mistakes - ie no for/while loops in JS1,2,3
* C0D3.com
  * API `/auth` will look at the cookie or off token header and send back user information. Challenges: Express-Session is only enabled on `api/graphql`. We need to turn off CORS for this route to enable access for c0d3.com students. 
  * Discord Oauth integration - research NextAuth for improved integration
  * settings page for changing password
  * Add `chat with me` button to comment section of challenge review 
  * DigitalOcean Integration 
  * Add "Graduates" on front page
  * ~~upgrading the bootstrap v5 and nextjs v12 are going to be two important updates that currently have blocking issues. Bootstrap needs class name migrations and next requires getting rid of the babel config file and fixing some issue with our apolloClient script not working for server side generation~~
  * See completed submissions from profile - browse other people's submissions

* IDEAS!
  * Solution discussion board ? (like leetcode problem discussion).
  * Grading rubric - Guidelines to encourage more students to review

Carry over- 
  * Content Improvements  
    * Git problems -- make git games!
    * async await, and testing with async await 
    * Are you a windows user? link to chatroom to windows chatroom  
    * setting up webpack/babel, needs more info on it
    * module on tests
    * Messaging
      * People don't like (to address)
        * Recursion
      * change messaging on landing page
  * Review Process - interact with reviewer
  * Domain name / server (1 year) gift to students who gets pass JS4
    * DO's API -> create a server instance for students who complete JS4
    * Registrar (DNS) API -> buy domain names
  * Email / notification problem
    * Segment users - JS0, JS1, JS2... JS6

