Looking for previous sprints? [Click Here](https://github.com/garageScript/c0d3-app/wiki/Previous-Sprints) for sprints held before May 22, 2022

Hosting a sprint? [How to host a sprint](https://github.com/garageScript/c0d3-app/wiki/How-to-host-sprint-meetings)

# Sprint Primordial/Chthonic Greek deities

## Sprint [Uranus](https://en.wikipedia.org/wiki/Uranus_(mythology)) - Dec 4 - Flacial

**General**

- Updated 9 Dependencies
- Mitigated an attack to one of our servers that is responsible to provide dummy data whenever Vercel tries to deploy a PR preview. The server had weak security, and therefore it was an easy target.

**Features**

- [Create the page for adding new lessons](https://github.com/garageScript/c0d3-app/pull/2538)

**Fixes**

- [Highlight HTML syntax when reviewing submissions](https://github.com/garageScript/c0d3-app/pull/2551)
- [Disallow alerts from being dismissed in the admin/alerts page](https://github.com/garageScript/c0d3-app/pull/2530)
- [Fix a typo in JS3 page 3](https://github.com/garageScript/c0d3-app/pull/2560)

**Improvements**

- [Hide sentry source map from the HTML in production](https://github.com/garageScript/c0d3-app/pull/2534)
- [Update the preview-db GitHub action to connect to the server with a private key](https://github.com/garageScript/c0d3-app/pull/2567)
- [Seed the database with dummy modules and exercises](https://github.com/garageScript/c0d3-app/issues/2296)
- [Add the ability to pass custom Dropdown toggle style/component](https://github.com/garageScript/c0d3-app/pull/2556)



## Sprint [Trophonius](https://en.wikipedia.org/wiki/Trophonius) - Nov 27 - Harry

**General**
- Updated 12 Dependencies

**Fix**
- [Align text & icon to the center](https://github.com/garageScript/c0d3-app/pull/2531)


## Sprint [Triptolemus](https://en.wikipedia.org/wiki/Triptolemus) - Nov 20 - Harry

**General**
- Updated 10 dependencies

**Fixes**:
- [Fixed Typos in JS1 and JS2](https://github.com/garageScript/c0d3-app/pull/2516) 
- [Fixed Mismatching item names in AdminLessonSideNav component](https://github.com/garageScript/c0d3-app/pull/2515)
- [WIP-4: Replace ._get with proper typed value](https://github.com/garageScript/c0d3-app/pull/2514)
- [WIP-3: Replace ._get with proper typed value](https://github.com/garageScript/c0d3-app/pull/2513)


## Sprint [Thalassa](https://en.wikipedia.org/wiki/Thalassa) - Nov 13 - Flacial

**General**

- Updated 11 dependencies 

**Features**

- [Create challenges page](https://github.com/garageScript/c0d3-app/pull/2491)
  - This page will be used to add/update lessons challenges
- [Add an Info Alert when there's nothing to review](https://github.com/garageScript/c0d3-app/pull/2492)
  - Now when there's nothing to review, it shows an alert that tells you that.

**Improvements**

- [ci(github-action): Add preview deployment initializing workflow](https://github.com/garageScript/c0d3-app/pull/2494)
  - Whenever a PR is merged that udpates `schema.prisma` file, we'd end up ssh-ing into the preview deployment database server and manually update the database. Now whenever a PR is merged, a GitHub-action workflow automate this for us.
- [WIP: Replace loads get method `._get` with a proper typed value using optional chaining `?.`](https://github.com/garageScript/c0d3-app/pull/2506)

## Sprint [Tartarus](https://en.wikipedia.org/wiki/Tartarus) - Nov 6 - Harry

**General**
- Updated 14 dependencies

**Features**

- [Included session in GraphQL Playground requests so that users don't have to change settings after each deployment](https://github.com/garageScript/c0d3-app/pull/2474)
- [Added GraphQL queries to getExerciseComments and getChildComments](https://github.com/garageScript/c0d3-app/pull/2480)
- [Added getExerciseComments and getChildComments query files and generated hooks](https://github.com/garageScript/c0d3-app/pull/2485)
- [Added info alert to inform users that have passed a lesson that there is nothing to review](https://github.com/garageScript/c0d3-app/pull/2492)

**Refactor**
- [Make refetch prop type generic](https://github.com/garageScript/c0d3-app/pull/2472)

## Sprint [Pontus](https://en.wikipedia.org/wiki/Pontus) - Oct 30 - Flacial

**General**

- Updated 15 dependencies 

**Features**

- [Create the page for managing flagged exercises](https://github.com/garageScript/c0d3-app/pull/2448)

**Fixes**

- [Temporary fix for flaky snapshot](https://github.com/garageScript/c0d3-app/pull/2461) 

**Improvements**

- [Create a query to get all the Challenges](https://github.com/garageScript/c0d3-app/pull/2459)
- [Add the ability to add exercise comments in the backend](https://github.com/garageScript/c0d3-app/pull/2468) 
- [Create a query to get all the Modules](https://github.com/garageScript/c0d3-app/pull/2471)



## Sprint [Phanes](https://en.wikipedia.org/wiki/Phanes) - Oct 23 - Flacial

**General**
- Updated 10 dependencies

**Fixes**

 - [Student account suddenly disconnect from Discord upon page refresh](https://github.com/garageScript/c0d3-app/pull/2432)

**Improvements** 

- [Include Discord user info in the session query](https://github.com/garageScript/c0d3-app/pull/2431)
- [Add necessary fields to getExercises query](https://github.com/garageScript/c0d3-app/pull/2433)
- [Create ExerciseComment database table](https://github.com/garageScript/c0d3-app/pull/2404)
- [Redesign AdminLessonExerciseCard to look good on mobile](https://github.com/garageScript/c0d3-app/pull/2437)

## Sprint [Persephone](https://en.wikipedia.org/wiki/Persephone) - Oct 16 - Harry

**General**

- Updated 12 dependencies

**Improvements**
- [Removed unnecesary TODO tag](https://github.com/garageScript/c0d3-app/pull/2409)
- [Update AdminLessonCardExercise types and getExercises query](https://github.com/garageScript/c0d3-app/pull/2410)


## Sprint [Ourea](https://en.wikipedia.org/wiki/Ourea) - Oct 9 - Flacial

**General**

 - Updated 9 packages

**Features**

 - [Add markdown support to DOJO exercise page](https://github.com/garageScript/c0d3-app/pull/2389)
 - [Display a message that indicates the completion of the exercises upon reaching the last exercise](https://github.com/garageScript/c0d3-app/pull/2391)
 - [Add the ability to go back to the mentor page once the mentor is done creating exercises](https://github.com/garageScript/c0d3-app/pull/2393)

**Improvements**

- [Add exercise page path (`/exercises`) as constant](https://github.com/garageScript/c0d3-app/pull/2403)
- [Create LessonTabs component. It'll serve as a way to quickly switch between lesson pages such such challenges, exercises, and mentor exercises.](https://github.com/garageScript/c0d3-app/pull/2394)
- [Remove unnecessary prop from Exercise component](https://github.com/garageScript/c0d3-app/pull/2389)
- [Rename `ExerciseItem` type to `ExerciseListItem`](https://github.com/garageScript/c0d3-app/pull/2389)

**Fixes**

 - [NavCard navigation items text no longer wraps](https://github.com/garageScript/c0d3-app/pull/2392)
 - [Fix an issue where students couldn't submit an HTML file for JS3/10](https://github.com/garageScript/c0d3-cli/pull/63)

## Sprint [Moirai](https://en.wikipedia.org/wiki/Nyx) - Oct 2 - Harry

**General**
* Updated 17 dependencies

**Features** 
*   [Fixed overflowing text between 768px and 991px on DOJO exercise card](https://github.com/garageScript/c0d3-app/pull/2348)
*   [Show next question button after user answers exercise correctly](https://github.com/garageScript/c0d3-app/pull/2349)
*   [Enabled playground for preview deployments](https://github.com/garageScript/c0d3-app/pull/2354)
*   [Mark exercise answered based on user answers](https://github.com/garageScript/c0d3-app/pull/2351)
*   [Created Discussions card component initial design](https://github.com/garageScript/c0d3-app/pull/2339)
*   [Added DOJO exercise submissions to backend](https://github.com/garageScript/c0d3-app/pull/2370)
*   [Created main mentor page](https://github.com/garageScript/c0d3-app/pull/2367)
*   [Persist exercise submissions when user submits exercise submission. Answered questions now get stored on backend](https://github.com/garageScript/c0d3-app/pull/2381)

**Fixes:**
  * [Fixed username.test inconsistent test results](https://github.com/garageScript/c0d3-app/pull/2369)
*   [Fixed broken AppNav buttons style on mobile](https://github.com/garageScript/c0d3-app/pull/2363)

**Refactor:**
  * [Simplified exercises list mapping to a single location](https://github.com/garageScript/c0d3-app/pull/2355)
*   [Removed 'any' type in DiffView and ReviewCard](https://github.com/garageScript/c0d3-app/pull/2373)



## Sprint [Moirai](https://en.wikipedia.org/wiki/Moirai) - Sept 25 - Flacial

- General
  - Updated 7 dependencies
- Features
  - [Add exercise card component to DOJO](https://github.com/garageScript/c0d3-app/pull/2323)
  - [Integrate the backend with DOJO exercises frontend](https://github.com/garageScript/c0d3-app/pull/2335)
  - [Change the type of the exercises to non-nullable and fix react key bug](https://github.com/garageScript/c0d3-app/pull/2336)
  - [Make DOJO exercises list responsive](https://github.com/garageScript/c0d3-app/pull/2342)
  - [Make DOJO exercise card responsive](https://github.com/garageScript/c0d3-app/pull/2344)
  - [Make the new button component responsive](https://github.com/garageScript/c0d3-app/pull/2346)
- Fixes
  - [Fix misleading error message when the user isn't found](https://github.com/garageScript/c0d3-app/pull/2327)
  - [Fix buttons styles after bootstrap update](https://github.com/garageScript/c0d3-app/pull/2329)

## Sprint [Melinoë](https://en.wikipedia.org/wiki/Melino%C3%AB) - Sept 18 - Harry

**General:**
- Updated 14 dependencies

**Changelog:**

**Features:**
 - [Created New Dojo Exercises Card component](https://github.com/garageScript/c0d3-app/pull/2323)
 - [Created add-exercise page](https://github.com/garageScript/c0d3-app/pull/2285)
 - [Added New Button Component, mainly to be used in DOJO](https://github.com/garageScript/c0d3-app/pull/2316)
 - [Updated Admin Lesson Page Links to new lesson pages](https://github.com/garageScript/c0d3-app/pull/2306)
 - [Updated QueryInfo component to take custom error message](https://github.com/garageScript/c0d3-app/pull/2297)
 - [Added exercise preview cards to DOJO exercises page](https://github.com/garageScript/c0d3-app/pull/2281) 

**Fixes:**
 - [Updated Iprops Interface on _app.tsx for compatibility with Next version 12.3.0](https://github.com/garageScript/c0d3-app/pull/2286) 
 - [Renamed __variables.module.scss to _variables.module.scss so 'jump-to-source' works](https://github.com/garageScript/c0d3-app/pull/2283)
 - [Changed Modal components from Modal.Body(react-bootstrap/Modal library) to ModalBody(react-bootstrap), Modal.Header to ModalHeader, etc. in SubmissionComments component](https://github.com/garageScript/c0d3-app/pull/2284)
 - [Fixed issue where unlink/connect discord button appears for profiles that aren't the user's](https://github.com/garageScript/c0d3-app/pull/2319)
 - [Updated user dropdown menu toggle button from div element to a button element](https://github.com/garageScript/c0d3-app/pull/2322)


## Sprint [Iacchus](https://en.wikipedia.org/wiki/Iacchus) - Sept 11 - Flacial

**General:**    

- Updated 7 dependencies

**Changelog:**

 - [Added the ability to Edit Comments](https://github.com/garageScript/c0d3-app/pull/2278)
 - [Created the structure of the DOJO Exercises page](https://github.com/garageScript/c0d3-app/pull/2258)
 - [Added the ability to unlink discord](https://github.com/garageScript/c0d3-app/pull/2259)
 - [Remove username from the app navigation bar](https://github.com/garageScript/c0d3-app/pull/2274)
 - [Ignore `storybook-static/ ` when pushing to GitHub](https://github.com/garageScript/c0d3-app/pull/2277)
 - [Make `AdminLessonNav` component more generic and rename it to `NavCard`](https://github.com/garageScript/c0d3-app/pull/2272)
 - Create a separate database for our non-production deployments

**Fixes:**

- [Hide the lesson submissions when there are none.](https://github.com/garageScript/c0d3-app/pull/2273)
- [Set the Button background color to transparent on focus & active states](https://github.com/garageScript/c0d3-app/pull/2271)

**⚠️ Engineering changes**

Due to the slow understandable PRs reviewing, it now takes a single approval/review for a PR to be eligible for merging.

## Spring [Hemera](https://en.wikipedia.org/wiki/Hemera) - Sept 4 - Harry

- **General:**
   - Updated 7 dependencies

- **Features:**
   - [Added resolver to unlink Discord account](https://github.com/garageScript/c0d3-app/pull/2244)
   - [Fixed bugs with AdminLessonSideNav component and added vertical scrollbar](https://github.com/garageScript/c0d3-app/pull/2236)
   - [Created QueryInfo component that shows if an admin or mentor page has been updated successfully, is loading, or failed](https://github.com/garageScript/c0d3-app/pull/2196)
   - [Updated DropdownMenu component to set selected option as the active item.](https://github.com/garageScript/c0d3-app/pull/2189)

- **Fix:**
   - [Alerts can now be dismissed.](https://github.com/garageScript/c0d3-app/pull/2216)
   - [Removed unnecessary forgot-password full page load](https://github.com/garageScript/c0d3-app/pull/2247)
   - [Remove full page load link from confirm/[token] page](https://github.com/garageScript/c0d3-app/pull/2248)


## Sprint [Hecate](https://en.wikipedia.org/wiki/Hecate) — Aug 28 - Flacial

- **General:**
    - Update 18 dependencies

- **Changelog:**    
    - Fixed several typos in JS3 ([#2218](https://github.com/garageScript/c0d3-app/pull/2218)) ([#2205](https://github.com/garageScript/c0d3-app/pull/2205))
    - Created a helper function that checks for existence of an admin and/or user for certain resolvers ([#2219](https://github.com/garageScript/c0d3-app/pull/2219))
    - Fixed an issue where an Alert couldn't be dismissed by default ([#2216](https://github.com/garageScript/c0d3-app/pull/2216))

## Sprint [Hades](https://en.wikipedia.org/wiki/Hades) — Aug 21 - Sly

- **General**:

	- Updated **9 dependencies**.

- **Changelog**: 

	- [Update Alert component styles](https://github.com/garageScript/c0d3-app/pull/2160): Fixed and updated various styles for the Alert component.
	- [Update Error page components](https://github.com/garageScript/c0d3-app/pull/2183): New updates to the error component to be more uniform and reusable.
	- [Create addExercise hook](https://github.com/garageScript/c0d3-app/pull/2190): This PR creates a hook for addExercise mutation to make it possible to add exercises.
	- [Redesign ExercisePreview Card](https://github.com/garageScript/c0d3-app/pull/2191): Updated the Exercise preview to match the new design.
	- [withUserContainer helper](https://github.com/garageScript/c0d3-app/pull/2166): This PR creates a helper method to use with any resolvers that checks for user id.
	- Various typo fixes on curriculum!

## Sprint [Gaia](https://en.wikipedia.org/wiki/Gaia) — Aug 14 - Harry

**C0D3**

General
- Updated 12 dependencies

Features
- Refactored Component folder structure for ContributorCard, ConnectToDiscordModal, and CommentBox

**C0D3 CLI**
- Added feature that listed files submitted if user tries to submit more than 1 file.
- Bumped from v2.3.1 to v2.3.2

**FreeDomains**
- Solved the issues with SSH keys where users got denied permission when trying to push changes to their repos 

## Sprint [Eros](https://en.wikipedia.org/wiki/Eros) — Aug 7 - Flacial

**General**
- ~14 dependabot package updates

**C0D3**

Features
- Set password from signup page instead of going to a different page

Fixes
- Fix a typo in js3/preflight (Thanks @code4christ for fixing it!)

**C0D3-CLI**

Features
- Verify if the challenge file to be submitted is equal to the selected challenge to submit to.
  - If you modified `1.js`, and tried to submit to the 2nd challenge the select menu that appears after executing `c0d3 submit`, it'll throw an error and explain how you could solve it.

## Sprint [Erinyes](https://en.wikipedia.org/wiki/Erinyes) — July 31 - Harry

### **C0D3:**

**General**
- Updated 9 dependencies
- Reverted 1 dependency(Bootstrap from 5.2.0 to 5.1.3)

**Features**
- Refactored component folder structure for ChallengeMaterial, Card, and Breadcrumbs
- Moved all AdminLessonInputs component files into it’s own folder
- Upgraded Prisma to version 4.0
- Created a new Admin Lessons page.
- Added cross-env for better compatibility running scripts between Windows and Mac/Linux users

**Fix**
- Fixed issue for lessonSlugs page where matching snapshots previously did not work
 
### **MyProxy:**

**Fix**
- Fixed ssh key update path so that MyProxy gets all old keys right. Ssh keys used to reset periodically. Each time a new key got added, old keys were removed involuntarily from the ssh organization file. We used to manually fix by copying old keys into the ssh organization file. 



## Sprint [Erebus](https://en.wikipedia.org/wiki/Erebus) — July 24 - Flacial

**General**

Updated 22 dependencies

**Features/c0d3**

- Started refactoring our component folder structure to have all the component files under the same directory.

**Features/c0d3-cli**

- Auto-detect file issues before submitting

## Sprint [Demeter](https://en.wikipedia.org/wiki/Demeter) — July 17 - Harry

**General**
- Updated 15 dependencies

**Fixes/bugs**:
- Fixed lessonSlug test case that was failing at random times.
- Streamlined lesson content style which added margins and indentations for collapsible content(i.e. answers).
- Updated routing, which now uses lessonSlug instead of lessonID for reviewing challenge submissions links.

## Sprint [Chronos](https://en.wikipedia.org/wiki/Chronos) — July 10 - Flacial

**General**
- Updated 22 dependencies

**Features/c0d3**
- Create a GraphQL query document to get the flagged exercises
- Update the `sendSubmission` type to stop taking `cliToken` field (c0d3-cli doesn't need to send the `cliToken` now)

**Features/c0d3-cli**
- Stop sending the `cliToken` in the mutation that creates the submission as it's now sent in the authorization header
- Add Sentry to capture errors. If any unhandled error occurred, we shall now know about it!

## Sprint [Chaos](https://en.wikipedia.org/wiki/Chaos_(cosmogony)) — July 3 - Harry

- **General:**
  - Updated 19 dependencies

- **Features:**
  - Added ability to change color of copy button(copy code)
  - Created Exercise card which will represent individual Exercise on new Exercises page
  - Added flag and unflag mutations for Exercises
  
## Sprint [Angelos](https://en.wikipedia.org/wiki/Angelos_(mythology)) — June 26 - Flacial

- **General:**
  - Updated 13 dependencies

- **Features:**
  - Create a Lesson card that will be used to represent a Lesson in the new Lessons page

- **Fixes:**
  - Remove URL parameters (e.g, `/[id]`) from the Breadcrumb component items
  - Generate useDeleteExercise. The package GraphQL code-gen that we use to generate GraphQL types and hooks require us to manually create the mutation/query document in order to create a React hook

## Sprint [Ananke](https://en.wikipedia.org/wiki/Ananke) — June 19 - Flacial

- General:
    - Updated 10 dependencies
- Fixes:
    - Add a missing solution for a JS2 exercise
- Features:
    - Created a part of the new Admin lessons page for managing DOJO modules
    - Add flagged exercise-related columns to the database Exercise table (flaggedBy, flaggedAt, flagReason...etc)

## Sprint [Aion](https://en.wikipedia.org/wiki/Aion_(deity)) — June 12 By Sly

- **General:**  
	- Updated 22 dependencies.  
- **Fixes:**  
	- Fixed lessons typos.  
- **Features**:  
	- Redesigned adminLessonSideNav  
	- Refactor render prop into a functional component  
	- Refactor auto-fill order input in AdminLessonInputs component  

## Sprint [Aether](https://en.wikipedia.org/wiki/Aether_(mythology)) — June 5 By Flacial

Achievements:

- **General**
	- Updated 16 dependencies.
	- Added a section about reusing branches on the setup page (https://www.c0d3.com/docs/setup#reusing-your-branches).
- **Fixes**
	- The main app font was not loading because the font file name was incorrect.

## Sprint [Achlys](https://en.wikipedia.org/wiki/Achlys) — May 29 By Sly

Achievements:
- **General**:
	- Updated 12 dependencies.
- **Fixes**:
	- Low accessibility metrics: After the fix, the accessibility score went from 64% to 95%.
	- Freeze mock object: Freeze the `useSessionReturn` object, so it can't be mutated by tests.
	- Connect to discord modal appears for connected users: This fixes the issue where the modal keeps showing for connected users.
- **Features**:
	- Next-Auth: Add JWT and Session callbacks: This adds JWT and Session callbacks. It will help us set the user object into the session.
	- Next-Auth: Add Credentials provider: This will make it possible to call `signIn('credentials')` and start login/signup flow.
	- Add order column to module table: This will allow us to order the modules.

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

