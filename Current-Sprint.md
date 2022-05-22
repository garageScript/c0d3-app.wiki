Looking for previous sprints? [Click Here](https://github.com/garageScript/c0d3-app/wiki/Previous-Sprints) for sprints held before Nov 27, 2021

Hosting a sprint? [How to host a sprint](https://github.com/garageScript/c0d3-app/wiki/How-to-host-sprint-meetings)

# Sprint Constellations
A series of sprints dedicated to the constellations in the sky.

# Sprint Unknown - May 22 by Flacial

Achievements:
- 16 Dependabot package updates
- fix: Stories not working
- feat: Update our text elements (h1, h2, h3, code, small and large paragraphs) styles
- fix: Connect to discord modal appears for connected users

# Sprint [Virgo](https://en.wikipedia.org/wiki/Virgo_(constellation)) - May 17 by Amay

Achievements:
- Improved discord notifications
- Admin Module navigation

# Sprint [Ursa Major](https://en.wikipedia.org/wiki/Ursa_Major) - May 9 by Sly

This sprints achievements:


- Updated 4 dependencies.
- Features:
	- Create module inputs component
	- Add Rubik font
	- Add Fira Code font
	- Add Inter bold font
	- Add PTMono bold font
- Updates:
	- Add format to PT MONO font

# Sprint [Taurus](https://en.wikipedia.org/wiki/Taurus_(constellation)) - May 1 by Lihas

General
- 10 package updates

C0D3
- Updates
  - feat: Add text and color scss files based on updated design

- Fixes/Refactor
  - feat: Breadcrumbs dropdown not passing/storing the lesson ID
  - feat: PT-MONO font wasn't loading properly 
  - feat: Change to the appropriate discord environment variables
  - feat: Update AppNav tests to fix a production bug


# Sprint [Scorpius](https://en.wikipedia.org/wiki/Scorpius) - April 24 by Flacial

General
- 22 package updates
- New app design specification

C0D3
- Updates
  - feat: diff-viewer (where you code appears) file title is now truncated
      - Ellipsis will appear if the title is longer than the container’s width.
  - feat: Add Next.js router addon for storybook
      - It’ll help us mock Next.js router (e.g., useRouter)
  - feat: Create Breadcrumbs component
      - It’ll be used for Admin and Mentor pages (related to C0D3 DOJO)
  - feat: Redesign inputs form
  - feat: Redesign App navigation bar

- Fixes/Refactor:
  - feat: Move the toolbar component to ReactDiffViewer toolbar prop
  - feat: Update admin navigation component styles
  - refactor: Export diff-viewer toolbar component to a function

# Sprint [Reticulus](https://en.wikipedia.org/wiki/Reticulum) - April 17 by Sly

- 11 Dependabot package updates.

- This sprint's achievements:
  - C0D3: Refactor: Export repeated strings into an enum.
  - C0D3-CLI: fix: apk installing python by its alias
  - C0D3-JS5: We updated the selfiequeen demo for js5 to reflect the requirements.


# Sprint [Phoenix](https://en.wikipedia.org/wiki/Phoenix_(constellation)) - April 10 by Flacial

- 16 Dependabot package updates

This sprint's achievements:

C0D3

- fix: setup page ([https://www.c0d3.com/docs/setup](https://www.c0d3.com/docs/setup)) broken link that redirects to JS0 *(thanks to @chris.dev for reporting)*
- fix: typo in JS1 part 2 *(thanks to @zhenghongjie for reporting)*
- fix: storybook - storyshots snapshot keeps regenerating components props
    - Whenever we try to push our changes to the repo, the file keeps regenerating the props such as `id`. The solution was to give one of the components an `id` so it won't be regenerated every time

C0D3-CLI

- feat(git): auto-detect checkout from non-master branch
    - The CLI will now throw an error if the student didn’t checkout from master. A new Wiki page has been created to help on fixing this issue: [https://github.com/garageScript/c0d3-cli/wiki/Students-issues](https://github.com/garageScript/c0d3-cli/wiki/Students-issues)
    

C0D3r (discord bot)

- feat(bot): replace "/user find" with "/lookup"
    - The command to get a student’s username on Discord based on their C0D3 username

# Sprint [Ophiuchus](https://en.wikipedia.org/wiki/Ophiuchus) - Apr 02 by Sly

This week concludes sprint Ophiuchus! This constellation lies in the southern sky, on the celestial equator. Its name means “the serpent bearer” in Greek and it can be seen at latitudes between +80° and -80°.
    
- 20 Dependabot package updates.

This sprint's achievements:
- Feat: Added AdminLessonNav Component. This will help with organizing the lessons editing process later.
- Next-Auth: Wrap MyApp with SessionProvider.
- Next-Auth: Set req.user from the session in getSession.
- ref(@types): remove SignInReturn type.
- Added fragments to graphql queries.
- Feat: c0d3er bot New `/lookup` slash command, this will allow to get the user Discord username by their c0d3 username. Thanks to @VOID for the help!

# Sprint [Norma](https://en.wikipedia.org/wiki/Norma_(constellation)) - Mar 26 by Amay
This week concludes Sprint Norma! This constellation is in the southern hemisphere, so people living in silicon valley will never be able to see this constellation  unless they take a vacation to south america, australia, or antartica!

[relewa](https://www.c0d3.com/profile/relewa) has finished the curriculum and joined our engineering team.

This sprint's Achievements:
  - 15 Package updates
  - You can now login with Discord! No more username / password input! (To make this work you must first connect your discord account).
  - Bug fix: There was a bug in the admin page that makes it impossible to edit any lesson / challenge text because the cursor jumps to the end on every keystroke. This has been fixed!
  - UI fix: CSS fixes to polish a few UI issues (specifically, copy code button and the progress card padding).
  - Feature: Our backend now keeps track of which CLI version students are using to submit code. This way, if we do a major upgrade to the CLI, we would be able to notify the students using the older version.

Engineering changes: We noticed alot of code duplication when writing server side graphql return types for the different queries, so we started using graphql fragments! Read about fragments here: https://www.apollographql.com/docs/react/data/fragments/

# Sprint [Mensa](https://en.wikipedia.org/wiki/Mensa_(constellation)) (March 20) - by Flacial

-  ~15 Dependabot package updates

- Achievements:
  - Front end mutations for module componentsMessage
  - fix: Admin dropdown styles (centered and without underline now)
  - Organize GraphQL resolvers
  - style: Improve DiffViewer styles

# Sprint [Leo](https://en.wikipedia.org/wiki/Leo_(constellation)) (March 13) - by Lihas

- 11 Dependabot package updates
- Accomplishments:
    - fix: module resolver now includes lessons and users table when adding/deleting modules
    - update: login/signup resolvers now return the userId which was done to help with the next-auth integration
    - fix: accordion component is rendered without cutting off when body height is long
    - update: `queryResolvers` directory was renamed to `resolvers` for refactoring purposes
    - fix: resolved a security issue with submissions, now submissions are based on cliTokenId instead of userId. To learn more about this 
           issue, you can find the discussion [here](https://github.com/garageScript/c0d3-app/issues/1551)

# Sprint [Indus](https://en.wikipedia.org/wiki/Indus_(constellation)) (March 6) - by Flacial

Onboarded [Sly](https://github.com/SlyBouhafs) into the engineering team!

- 13 Dependabot package updates
- Accomplishments:
    - Initialize next-auth to be used for discord integration
    - fix: profile submission badge broken styles

# Sprint [Hydra](https://en.wikipedia.org/wiki/Hydra_(constellation)) (Feb 27) - by Flacial

- 5 Dependabot package updates
- Accomplishments:
    - Feat: add the ability to collapse submission files
    - Fix: empty comment get submitted (when “comment” is chosen as the type of the feedback)
    - Fix: signup page errors weren’t appearing
    - Feat: add loading spinner to the login/signup button in login/signup pages
    - Feat: add the ability to scroll horizontally in the `DiffViewer` to improve mobile experience
    - Fix: signup/login buttons in the nav appear for logged in users
    - Update: copyright year from 2021 to 2022

# Sprint [Gemini](https://en.wikipedia.org/wiki/Gemini_(constellation)) (Feb 21) - by Flacial

- 29 Dependabot package updates
- Accomplishments:
    - Add modules CRUD operations backend support for C0D3 Dojo
    - Integrate Copy button component into the UI
    - Minor changes to the `DiffView` component to improve mobile experience
    - Integrate Comment delete button into the UI
    - Fix: `LessonCard` completion badge styles aren't applied
    - Fix: Lessons progress styles in the profile page weren’t applied

# Sprint [Fornax](https://en.wikipedia.org/wiki/Fornax) (Feb 12) - by Lihas

- 14 Dependabot package updates
- Accomplishments:
  - Added backend support for deleting comments while reviewing submissions
  - Created a copy button component which can be used to copy text to a user's clipboard

# Sprint [Equuleus](https://en.wikipedia.org/wiki/Equuleus) (Feb 6) - by Flacial

- 32 Dependabot package updates
- Accomplishments:
  - Feature: Challenge description can be viewed from within the submission!
  - Created the GraphQL type definitions for C0D3 Dojo modules

# Sprint [Draco](https://en.wikipedia.org/wiki/Draco_(constellation)) (Jan 30) - by Ago3
* 23 Dependabot package updates
* Accomplishments:
  * Major bootstrap version upgrade! There were quite a few breaking changes, read about bootstrap v5 [upgrades here](https://getbootstrap.com/docs/5.1/migration/). 
  * Started implementation of [C0D3 Dojo](https://github.com/garageScript/c0d3-app/issues/1192) - with lesson module database table creation.
* General Updates: Sprint has been moved to 10pm PST every saturday!

# Sprint [Canis Major](https://en.wikipedia.org/wiki/Canis_Major) (Jan 23) - by Ago3
* Onboarded 2 new engineers! [lihas](https://www.c0d3.com/profile/lihas) and [stolethesauce](https://www.c0d3.com/profile/stolethesauce)
* ~60 Dependabot package updates
* Accomplishments:
  * Upgraded NextJS (our core framework) to v12! This is their [biggest release ever](https://nextjs.org/blog/next-12) with many cool features. This upgrade was important to us because alot of our libraries are upgraded to only support native es modules and we couldn't upgrade them because our NextJS framework does not support native es modules. We hope to slowly take advantage of more benefits of this upgrade like using their rust compiler instead of babel.
    * This upgrade caused a production issue because during live build, a package caused [a backend error](https://github.com/garageScript/c0d3-app/pull/1325) that only happened on our live environment!
  * Bug Fix: When you login with an error like incorrect password, it will now show you the correct error message! Previously it was showing undefined
  * Bug Fix: When you review submissions, when you click on preview mode you may notice a big jump in height. This has been fixed!
* General Updates: Sprint has been moved to 9:30pm PST every saturday!

# Sprint [Bootes](https://en.wikipedia.org/wiki/Bo%C3%B6tes) (Dec 25) - By Amay
* 18 Dependabot package updates
* 4 Lesson Content updates

# Sprint [Aquarius](https://en.wikipedia.org/wiki/Aquarius_(constellation)) (Nov 27) - By Amay
* Onboarded [our new engineer](https://www.c0d3.com/profile/angs0) 
* Accomplishments
  * Allows users to opt out of connecting to Discord and continue using the app without connecting to discord.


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

