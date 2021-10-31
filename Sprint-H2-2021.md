# Sprint Info
- Weekly on Saturday, 9pm PST.

GOAL: Improve Existing Experience

[Stats](https://github.com/garageScript/c0d3-app/wiki)

* TODO: 
  - [x] Allow anonymous users to view the curriculum
  * Content Improvements  
    * Git problems -- make git games!
    * after js3, people stop js4, classes are hard in js4, section on OOP
    * async await, and testing with async await 
    * Are you a windows user? link to chatroom to windows chatroom  
    * setting up webpack/babel, needs more info on it
    * module on tests
    * Messaging
      * People don't like (to address)
        * Recursion
      * change messaging on landing page
  * Improve CLI -- better detection against bad submissions, no for/while loops
  * Review Process
    * Not being able to comment on reviews -- it should be easier to have a conversation with the reviewer
      * Add `chat with me` button to comment section of challenge review 
    * Students disagree with reviewer
  * Domain name / server (1 year) gift to students who gets pass JS4
    * DO's API -> create a server instance for students who complete JS4
    * Registrar (DNS) API -> buy domain names
  * Email / notification problem
    * Segment users - JS0, JS1, JS2... JS6
  * Add user testimonials on front page

### Potential features:
 * API `/auth` will look at the cookie or off token header and send back user information. Challenges: Express-Session is only enabled on `api/graphql`. We need to turn off CORS for this route to enable access for c0d3.com students. 
 * Have CLI check latest version against npm repository
 * Discord Oauth integration - research NextAuth for possible integration
 * settings page

# Summary ( May 18 - Oct30)
* Migration ALL lesson docs from notion to our self hosted curriculum
* Mobile support
* Inline code submission review (with threads!)
* Completed Mattermost deprecation and migrated to discord
* Discord Bot - Updates corresponding discord room on user submission / lesson passing
* View past submissions (previously only 1 submission could be viewed, there were no history)
* Infrastructure - Sentry.io and logflare
* Faster rendering
* Improved TextArea with markdown UI
* Discord integration (profile page and connecting discord to c0d3 account)

## Oct 30 - Hosted by Amay
* Accomplishments - 9 PRs merged
  * Discord modal - Force students to connect with Discord account.
  * Prepare repository to upgrade to TypeScript 4.4 - try catch did not have error type, added it in
  * Seed data to contain proper links (remove notion)
  * Add header links

## October 23 - Sprint [Zucchini](https://en.wikipedia.org/wiki/Zucchini) - Hosted by Charles
* Accomplishments - 2 PRs Merged
  * Allow robots to index /profile/<user> pages
  * Fixed time/date related failing snapshot tests

## October 16 - Sprint Yuzu - Hosted by Amay
* Accomplishments - 1 PR Merged
  * Markdown toolbar to teach you markdown!

## October 9 - Sprint Ximenia - Hosted by Amay
* Accomplishments - 0 PRs Merged

## October 2 - Sprint Watermelon - Hosted by Iner
* Accomplishments - 1 PR Merged
  * Feature/react managed undo - Allows undo functionality within MdInput component on the Review Page

## September 25 - Sprint Valencia Orange - Hosted by Tom
* Accomplishments - 1 PR merged 
  * Refactored logout component into separate component. This allows the discord connect page can use it without duplicating code. [#1132](https://github.com/garageScript/c0d3-app/pull/1132) 
  * Settled on a new functional API design for the upcoming markdown toolbar feature. [Design docs](https://github.com/garageScript/c0d3-app/issues/1125) and [proof of concept code sandbox](https://codesandbox.io/s/epic-silence-k8bz0?file=/src/App.js)

## September 18 - Sprint [Ugni](https://en.wikipedia.org/wiki/Ugni) - Hosted by Charles
* Accomplishments - 2 PRs merged
  * You can now see your Discord info - go to c0d3.com/discord/connect, complete the auth flow, then go to c0d3.com/profile/<username>
  * typo fix on review challenge page

## September 11 - Sprint Tomato - Hosted by Amay
* Accomplishments! 4 PRs merged, 4 dependabot updates
  * Verified c0d3.com with Google Search! (But, no data)
  * Fully migrated to self hosted lessons!
* Received our first content change PR

## September 4 - Sprint Starfruit - Hosted by tomrule007
* Accomplishments
   * 3 dependabot update
   * Discord connect page is complete [PR #1102](https://github.com/garageScript/c0d3-app/pull/1102)
      * users can now goto https://www.c0d3.com/discord/connect and link their discord account to their c0d3 account (response page is still a work in progress)
      * This will allow future features like c0d3 bot sending direct message notifications and profile page displaying users discord username / avatar. <br> _\*Waiting on response page / profile integration before making it a live part of the signup/login user flow._
   * `userInfo` graphQL query now returns user discord name / avatarURL [PR #1101](https://github.com/garageScript/c0d3-app/pull/1101)
      * first step of integrating discord information into profile page 
   * Update `posthog` analytics to use `NEXT_PUBLIC_*` prefix environment variable [PR #1103](https://github.com/garageScript/c0d3-app/pull/1103)
      * Next.js strips all prefixed keys from hitting the frontend as an extra security step which was preventing our user analytics data from flowing
   * Refactor comment input box write/preview buttons to be bootstrap tab nav buttons [PR #1107](https://github.com/garageScript/c0d3-app/pull/1107)
      * Also includes minor change adding placeholder text to preview mode and minHeight to preview mode to reduce layout shifts when switching between write and preview mode. 
## August 28 - Sprint Rambutan - hosted by Prox
* Accomplishments
   * 11 dependabot updates
   * tomrule007 updated as on contributor to C0d3
   * Self hosted lessons
      * need to address 500 errors
         * Possible permission issue with vercel lambda functions. 
         * Query from github alternative - research
   * Remove duplicate types in @Types
   * PNG Version of assets for Discord bot
   * Custom hook useBreakpoint - implemented in LessonTitleCard
   * Created url to connect discord to c0d3.com account - [Discord oauth Link](https://discord.com/oauth2/authorize?client_id=845470281283665970&redirect_uri=https%3A%2F%2Fc0d3.com%2Fapi%2Fauth%2Fcallback%2Fdiscord&response_type=code&scope=identify%20email%20guilds.join%20gdm.join)
* Process
   * Remove goals to issue board - central location

* Goals
   * Try to get oauth working - Backend in place
   * Integrate self-hosted lessons into current curriculum page.
      - [x] Write tests for `[sublesson]` page and SSG utility functions
      - [ ] update db to point to new lesson page
   * Complete markdown-toolbar for MdInput Component [#1013](https://github.com/garageScript/c0d3-app/pull/1013)
      - [ ] add hotkey support
      - [ ] multiline support
      - [ ] correctly update highlighted text
      - [ ] write tests
   * Improve graphql test mock data types.
   * Debug failing tests in components/ChallengeMaterial.test.js when not run in band on some machines.
   * Solve setting UTC timezone for test environment on windows. 

## August 21 - Sprint Pomegranate: hosted by cko
* Accomplishments
   * 13 dependabot updates
   * added slug field to lesson (for example, url is now /curriculum/js5 instead of /curriculum/24) - dev environment more closely matches production
   * reduced number of requests by 50% by removing all the unnecessary fetch requests in challenge review count
   * discord bot updated to use lesson slug urls
   * reorganized validation code in helper folder
   * removed outdated steps from development setup wiki

## August 14 - Sprint Orange: Hosted by Tom
* New team member! Welcome [InerLeeLofgren](https://github.com/InerLeeLofgren)
* Accomplishments
  * 5 dependabot updates
  * New feature: `login` page return from redirect! Automatically return users to original page after logging back in <br> _Example: Logged out user visits `/review/[lesson]` -> gets redirected to `login` -> after login automatically returns to  `/review/[lesson]` (see pr [#1033](https://github.com/garageScript/c0d3-app/pull/1033) for details)_
  * Improved UI/UX: submission iteration buttons now show the status of the submission with the outline color and selected submission with the solid color fill. <br>
![submission button states](https://user-images.githubusercontent.com/20666236/129456623-14b822f9-6bc9-40a7-846b-3f8c1712255f.png) <br> _See pr [#1036](https://github.com/garageScript/c0d3-app/pull/1036) for details_
  * Refactor/Migration: Renamed Lesson field `isPassed` to `passedAt` and converted to Date type to correctly represent that it was holding a timestamp and not a boolean value. Also removed extra unused fields `isTeaching` & `isEnrolled` [YAGNI!](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)  (See pr [#988]( https://github.com/garageScript/c0d3-app/pull/988) for details)
  * Improved DX (Developer Experience): Added support for nextjs eslint plugin for nextjs specific hints (See pr [#1032](https://github.com/garageScript/c0d3-app/pull/1032) for details)
* Goals
   * Try to get oauth working.
   * Integrate self-hosted lessons into current curriculum page.
   * Improve graphql test mock data types.
   * Debug failing tests in components/ChallengeMaterial.test.js when not run in band on some machines.
   * Solve setting UTC timezone for test environment on windows. 

## August 7 - Sprint Nectarine: Hosted by Amay
* Accomplishments
  * Merged last sprint's pending pull requests: [Sentry logging update](https://github.com/garageScript/c0d3-app/pull/985) and [Hydration Bugfix](https://github.com/garageScript/c0d3-app/pull/977)
  * New Feature! Reviewing input textarea now resizes as you type, solving a pet peeve of many of our students!
    * ![TEXTAREA](https://user-images.githubusercontent.com/17365077/128428111-8720c746-efc0-41fd-a791-567b71b0078a.gif)
  * Login and Signup pages loads FASTER now because they are now generated statically!
    * This also makes our snapshots testing easier to write and runs faster.
  * Upgraded tests to use prisma's deep mock for database data mocking!
* Goals
   * Try to get oauth working.
   * Integrate self-hosted lessons into current curriculum page.
   * Improve graphql test mock data types.
   * Debug failing tests in components/ChallengeMaterial.test.js when not run in band on some machines.
   * Solve setting UTC timezone for test environment on windows. 

## July 31 - Sprint Mango: Hosted by Amay
* Good News! @Herman and @Alex are starting as full time software engineers!
* Accomplishments - Documentation about [how submissions are rendered onto c0d3.com](https://github.com/garageScript/c0d3-app/wiki/Submissions-rendering)
* 3 Dependabot updates

## July 24 - Sprint Lime: Hosted by Charles
* Goals
   * Integrate self-hosted lessons into current curriculum page.
   * Try to get oauth working.
   * Improve graphql test mock data types.
   * Debug failing tests in components/ChallengeMaterial.test.js when not run in band on some machines.
   * Solve setting UTC timezone for test environment on windows. 
* Changes
   * 9 dependabot updates
   * Updates the way we check if lesson has passed (due to new multiple submissions feature)
   * Some UI improvements to our form fields and redirects an old broken route
   * Added robots.txt spec to our website and a nice Apple touch icon 

## July 17 - Sprint Kiwi: Hosted by Alex
* Goals
   * solve self-hosted lessons importing into current curriculum page.
   * continue working on Discord bot - Try to get Next-auth working.
   * improve graphql test mock data types
   * Debug failing tests in components/ChallengeMaterial.test.js when not run in band on some machines
   * Solve setting UTC timezone for test environment on windows 
   

## July 10 - Sprint Jackfruit: Hosted by Thomas
* setup Logflare as our logdrain for vercel (with alerts coming to discord)
* refactor challenge status messages to handle our new multiple submissions
* Setup sentry.io logging for our server side code
* Improved mobile view layout on curriculum page reducing white space

## July 3 - Sprint Honeydew:  Hosted by Guilherme
* New team members!
  * [tomrule007](https://github.com/tomrule007)
  * [bilge](https://www.c0d3.com/profile/bilge)
* agreed on replacing lodash's `_.get` with the coalescing chain operator `?.` on our codebase
* new submission selector in review and challenges pages for viewing past submissions
* 12 Dependabot updates

## June 26 - Sprint Grapefruit: Hosted by Herman
*  Goals
    * continue proofreading self-hosted lessons 
    * continue working on Discord bot

* 13 Dependabot updates
* Herman to look at and explain current Sentry.IO setup. 
* Backend update to have `overwritten` as submission status
* Continuation of deprecating mattermost on backend. 
* Bump jest to v27.0.5



## June 19 - Sprint Fig: Hosted by Charles
Goals - 
* Send emails with AWS SES
* Start proofreading self-hosted lessons

* 10 dependabot updates.
* Mailgun replaced with AWS SES!!
* use Caprover on our DO droplet for easier deployment
* upgrade NextJS from 10 to 11

## June 12 - Sprint ElderBerry: Hosted by Alex

* 11 Dependabot updates
* First draft of self-hosted lessons is [done](https://github.com/garageScript/c0d3-app/issues/555#issuecomment-855799622)
* Learn document is self-hosted in production
* Preparation for submission comments (backend changes and refactor of common components)

## June 5 - Sprint Durian: Hosted by Song 
* 3 Dependabot updates
* Update fetchpolicy - Solves a bug where number of submissions was rendering incorrectly because data was taken from cache instead of from the network.

## June 1 - Sprint Cantaloupe: Hosted by Herman
**Moving Sprint to Saturday Evening**
* 5 dependabot updates
* CLI updated to hide package-lock.json during review
* Add JS4 information to c0d3.com
* PR# 826 - Fix 404 bug with `useRouter`
* PR# 823 - add comments to lines feature
* PR# 818 - Fixed footer


## May 25 - Sprint Banana: Hosted by Charles

* 7 Dependabot updates
* DiffView Component added!
* Copyright year on footer updated!


## May 18 - Sprint Apple: Hosted by Amey

* 10 Dependabot updates
* Feature Update - Being able to comment on specific lines during submission review
  * API support and Database Changes
  * Comment box, thread UI componets
* If you are learning how to code on your phone, curriculum page should look better for you. :wink:
* We migrated JS3 away from notion into our own page. The links haven't been updated, so the only way to see this is to [visit this page directly](https://www.c0d3.com/curriculum/lessons/js3/preflight)