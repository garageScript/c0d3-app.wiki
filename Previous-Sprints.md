# Sprint Info
- Weekly on Sundays.

# [Sprint Constellations](https://github.com/garageScript/c0d3-app/wiki/Sprint-Constellations)

# Summary ( May 18 - Oct30)
This sprint, we have accomplished ALOT! We have bulletpoints and some pictures!

When we started up, our goal was:
> GOAL: Improve Existing Experience

And we did that! We observed students and solved issues that we thought would improve their learning experience.

* Migrated all lesson docs from notion to our self hosted curriculum
  * ![Migrate all lesson docs from notion to our self hosted curriculum](https://user-images.githubusercontent.com/686933/139568411-c4af8710-e9d0-4371-a802-43f8ac41f874.png)
* Mobile support
  * ![Mobile support](https://user-images.githubusercontent.com/686933/139568446-aad23cff-0488-4219-a711-d4e2abf17144.png)
* Inline code submission review (with threads!) AND improved TextArea with markdown UI
  * ![Editior, Inline code submission review (with threads!)](https://user-images.githubusercontent.com/686933/139568499-46a92081-a1cf-434c-9362-7004b90f7aca.png)
* Completed Mattermost deprecation and migrated to discord and launched our Discord Bot that updates corresponding discord room on user submission / lesson passing
  * ![Discord Bot ](https://user-images.githubusercontent.com/686933/139568527-378efccf-2edd-49e0-8c6f-27636a0de260.png)
* View past submissions (previously only 1 submission could be viewed, there were no history)
  * ![Screenshot from 2021-10-30 21-50-50](https://user-images.githubusercontent.com/686933/139568535-3cae9899-14bf-49cc-9432-c3aef291d525.png)
* Infrastructure Improvements:
  * Sentry.io, Logflare, Posthog integration
  * Faster rendering
* Discord integration (profile page and connecting discord to c0d3 account)
  * ![discord](https://user-images.githubusercontent.com/686933/139568584-8b2a0592-bfb0-4404-8490-d8cc215e0be6.png)
* Allow users to view the curriculum without being logged in.

## Oct 30 - Hosted by Amay
* Good news! Tom got a job as a Fullstack Software engineer and will be starting on Monday!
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

----

# Sprint H1 2021 Complete!

## May 11 - Sprint [zhenghongjie](https://www.c0d3.com/profile/zhenghongjie): Hosted by Alex

* 8 Dependabot updates
* Added JS2 to self-hosted lessons
* Added self-hosted Learn page
* Added separate jest config
* Updated navigation bar. Journey is renamed to Learn, Help link goes to Discord instead of Mattermost and there is no Contributors link anymore
* Added reminder to enable javascript on the front page


## May 4 - Sprint Alex: Hosted by Charles
* 11 Dependabot Upgrades
* 7 PRs merged
* Plan - schedule a Discord bot learning session
* Code Improvements 
  ** typeDef fixes
  ** sequelize completely replaced by prisma
  ** header links consolidated to Curriculum, Repo, Learn, and Community


## April 27 - sly * Hosted by Ammendable Amay
* 13 Dependabot Upgrades
* Finished CLI upgrades:
  * ~~Merge PR #545~~
  * ~~Deploy CLI updates~~
  * ~~Create Alert on c0d3.com~~
* Code Improvements
  * Typedef fixes, bug fixes, next image mock
  * Messaging / content updates
  * Sequelize -> prisma
* Header Titles now update as you navigate around the page (instead of always saying c0d3)
* Fix submission status



## April 20 - qyus * Hosted by Herman Wong
** Goals
* Migration plan to deprecate `mattermost` and [migrate users to discord](https://github.com/garageScript/c0d3-app/wiki/Process-Changes)
  ** Deploy OAuth with Discord
  ** We need notification when someone submits notification
* ~~Complete typedef migration of [this bug](https://github.com/garageScript/c0d3-app/issues/630)~~
* Upgrade CLI version - scheduled for 4/27/21 deployment
  * create alert on c0d3.com
  * needs to be deployed with PR#545 (typedef migration). 


** PRs merged
* Star comments on profile! Good job @cko! 
* dependabot hard at work - 18 merged PRs! 
* Bug Fix PR 
* Migrate to Next/Image for curriculum
* Progress card updates with percentage
* Profile page made responsive for mobile
* Fix `package.json` bug for windows
* Prisma refactoring


## April 13 - [patts](https://www.c0d3.com/profile/patts) * Hosted by Amazing Amey 
* Migration plan to deprecate `mattermost` and [migrate users to discord](https://github.com/garageScript/c0d3-app/wiki/Process-Changes)
* Complete typedef migration of [this bug](https://github.com/garageScript/c0d3-app/issues/630)
* 17 dependabot pr package updates
* Prisma db for dev setup (seed)
* Faster, more responsive curriculum page load! Previously, users had to sit through a loading screen flashing.
* Custom Discord Component integrated into the curriculum page.
* Code Improvements
  * remove unused libs
  * add setup pages
  * Typedef fixes

## April 6 - [ofriedheim](https://www.c0d3.com/profile/ofriedheim) * Hosted by Accurate Amey
* 12 Dependabot upgrades merged
* 8 Major PRs merged!
  * Slow and steady Prisma migration
  * We have [a logo asset now](https://raw.githubusercontent.com/garageScript/c0d3-app/master/public/assets/icon.svg)
  * typedef updates
    * Caused Production bug! Broke C0D3 CLI for 1 Day
  * Codebase cleanup
    * Remove swr, css updates
  * Support Mobile View - C0D3 on mobile layout improvements
  * Added more additional resources links for students to learn more
* [Migration to Discord](https://github.com/garageScript/c0d3-app/wiki/Process-Changes)

## Mar 30 - [noob](https://www.c0d3.com/profile/noob) * Hosted by Uber Ulisseus
6 major PRs merged!
* Added Prisma support
* Added mdx components and mdx support
* Made landing page static
* Started migrating from sequelize to Prisma (userInfoController)
* Fixed types in getLessonMentors

## Mar 23 - [jiwoo](https://www.c0d3.com/profile/jchoi136) * Hosted by Crispy Cranky Cilantro Carpenter Charles
3 PRs merged!
* We hit a milestone - tests are fully 100%
* Added tests for 404 and 500 pages
* Added css modules, remove next-sass 
* Start replacing Sequelize ORM with Prisma

## Mar 16 - [ie6](https://www.c0d3.com/profile/ie6) * Hosted by Hyper Hysterical Herman

 Next Goals: Migrate Apollo Client over to v3 and continue on adding tests. 

5 PRs merged! 
 * Fixed production bug by reverting bcrypt 5.0. Decided as a team to turn on production database for preview mode for better testing
 * Added test for _app
 * Added Charles as Contributor
 * Add DB_PORT as environmental variables
 * Corrected active link on Navbar

Additional Updates:
 * Got c0d3.com email to sign into Vercel


**Goal** - 100% coverage hopefully!

## Mar 8 - [h0i3](https://www.c0d3.com/profile/h0i3) * Hosted by Anonymous Anthony

* 3 PRs merged!
  * More tests by @ulisses!
  * Bug fixes - the Review Page was redirecting to the curriculum, but now its not because @ggwadera fixed it! :D 

## Feb 29  - [ggwadera](https://www.c0d3.com/profile/ggwadera) * Hosted by Glorious Guillerme

This week's sprint is very special as I'm hosting the sprint named after me :)

* 5 PRs merged!
  * More tests, coverage from 89% to 94%!!
  * Curriculum page now open to everyone
  * Enabled Github's Dependabot on our repo to keep our dependencies updated
* Added new browser based setup to our lesson using [Gitpod](https://gitpod.io), [check out here](https://www.notion.so/JS-0-Foundations-a43ca620e54945b2b620bcda5f3cf672#d9cea9b99f594af5b45cf14557055089)

**Goal** - Keep adding tests

## Feb 22  - [devwong](https://www.c0d3.com/profile/devwong) * Hosted by Amazing Amay
We feel like [devwong](https://www.c0d3.com/profile/devwong) has alot of potential, even though there's been 0 submissions so far. 

New Student! [cko](https://www.c0d3.com/profile/cko) - Joined our engineering team 

* 4 PRS merged!
  * Tests - https://github.com/garageScript/c0d3-app/issues/409
    * Increased 2% from 87 -> 89%.
* Bug fixes - If you go to [curriculum](https://www.c0d3.com/curriculum) as an unauthorized user you no longer see an error page!
* [New Stats Page](https://metabase.c0d3.com/public/dashboard/fb82398f-2395-44d5-ac6b-bc7982a70700?relative_date=thisweek) 

**Questions**
  * Typescript for tests? - E.G. Hard to test admin components. First, need to figure out types (some `id` uses strings, some ints, etc etc.).


**Unanimous policy changes**
  * Interviews required for joining engineering team.
    *  Backtrack for existing engineers
  * Students invited to the engineering chatroom after completing JS6 (challenge 1)

## Feb 17  - [Cko](https://www.c0d3.com/profile/cko) * Hosted by Useful Ulysses
* 7 PRS merged!
  * Fix GiveStar features
  * Add more tests
  * Reorganize public files

* Goals - Keep adding tests


## Feb 10 - [Bilge](https://www.c0d3.com/profile/bilge) * Hosted By Glorious Guilherme
* 4 PRs merged!
  * OpenGraph & Twitter meta tags
  * Error component
  * Profile tests
  * Updated page routes
* Goals - Keep making tests to merge in our PR to display real code coverage

## Feb 1 - [Aclivio](https://www.c0d3.com/profile/aclivio) * Hosted By Addicted Anthony
* 10 PRs merged!
  * GiveStarCard
  * Update dependencies
  * Migrate to apollo 3
* Goals - Make tests to merge in our PR to display real code coverage
  

-----

# Sprint Famous Engineers (2nd half 2020)

Todo: 

* TODO: Written content for publicity
  * Engineering onboarding - 
    * Storybook, snapshot testing, code coverage, mock functionalities
  * 26 weeks - 6 months journey. 
  * Overview of our curriculum 
  * JS5 - Debugging 
    * System design questions
  * JS4 - Machine Learning 101 in JavaScript
  * Platforms: dev.to, HN, medium, LinkedIn, (twitter account?)
    * Accounts: LinkedIn, twitter. 
  * C0d3.com - Vision
* Stats
  * How many users turn around to review other Challenges? 

### Potential features:
* Survey for TownHall.
* Feedback after ever lesson -> feedback for the reviewers.
  * Feedback from everyone.

## Oct 19 - [Kwame Yamgnane](https://en.wikipedia.org/wiki/42_(school)) * TBD Hosted By Guilherme
* Goals -
  * Stars Page - Cijin
  * Hacktoberfest


## Oct 12 - [Herman Wong](https://www.c0d3.com/profile/hwong0305) * Hosted By CSS Cijin
* Goals -
  * Stars Page - Cijin

* Done:
  * Updated Mattermost v5.27.0 - Guilherme
  * Set up 5 PR's to PayPal Hacktoberfest
  * PR merged - `getLessonMentors` for Give Star Feature - Cijin

* Number of feedbacks? Sahil (15), Anthony (42), Herman(10), Alexis(20), Song(3), Rahul(16), Cijin(22), Guillherme(18), Colton (15)

## Oct 5 - [Paul Vixie](https://en.wikipedia.org/wiki/Paul_Vixie) * Hosted By Sensational Sernie
* 3 PRs Merged
  * Alerts page done! Only tests are left.
  * Brought back our [feedback page](https://feedback.c0d3.com)
  * CI now detects lint changes!

## Sept 28 - [Alan Turing](https://en.wikipedia.org/wiki/Alan_Turing) * Hosted By Hyper Herman
* 6 PRs Merged
  * Added contribution Readme
  * Backend work for Alerts
  * Update Card component to allow color for title
  * Bug Fix 
* Add Contributors Section to readme.
* Goals -
  * Alerts Page, then use alerts pages promote feedback - Anthony
  * Stars Page / Refactor - Cijin
* Number of feedbacks? Sahil (15), Anthony (42), Herman(10), Alexis(20), Song(3), Rahul(16), Cijin(22), Guillherme(18), Colton (15)

## Sept 21 - [Richard Stallman](https://en.wikipedia.org/wiki/Richard_Stallman) * Hosted By Addicted Anthony
* 1 PR - Refactoring of lessons API files


@here Hi guys I am Addicted Anthony. Yesterday, I led the completion of our sprint for c0d3.com. [Richard Stallman](https://en.wikipedia.org/wiki/Richard_Stallman) created the GNU. When you type `ls` or commands like that into the terminal, it works because of him.

### Announcements!

* @h0i3, @greenc and I launched https://learndatabases.dev on [HACKER NEWS!](https://news.ycombinator.com/shownew)! If you have an account, please help us with an upvote (look for learndatabases)
* @uliss ( [profile](https://www.c0d3.com/profile/uliss) ) is joining our engineering team! He finished the curriculum yesterday. Congratulations!
* @coltonje95 is leaving our engineering team, he found a new opportunity at PayPal as a software engineer and started working there yesterday. Congratulations!

----

Last sprint We merged in 1 PRs. It just cleans up the code so @uliss has an easier time getting started.

### Lesson Completion Stats

**This Sprint Sept 15 - Sept 22, 2020 (12:00am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|0|0|0|1|0|1|1|

**The person that completed js6 was @uliss** 

----

Welcome to our 20 new students who joined in this sprint! @bytex07, @sloopnoob, @egber27, @mxguti, @krevedko, @aslhnaltn, @dummy, @redbaronram024, @jinho6225, @infinichan, @dinesh19feb, @alineayumi, @krava_vlad, @kvn, @mdleonidas, @rezeddin, @anario, @reezeddi, @us, @bilge

----
If anyone has feedback about c0d3.com, ideas, questions, concerns, you can send us feedback with our new feedback page: https://feedback.c0d3.com/

Read previous updates: https://github.com/garageScript/c0d3-app/wiki/Sprint-H2-2020

This sprint's lead is going to be @cijin 

## Sept 14 - [Dennis Ritchie](https://en.wikipedia.org/wiki/Dennis_Ritchie) * Hosted By Casual Colton
* 1 PR - Refactor error handling

@here I am Casual Colton, last Monday I led the completion of our sprint for c0d3.com. (This will be a combined update for the past 2 sprints). [Dennis Ritchie](https://en.wikipedia.org/wiki/Dennis_Ritchie) created the C programming language. 

### Announcements!

* @cijin ( [profile](https://www.c0d3.com/profile/cijin) ) is joining our engineering team! He finished the curriculum. Congratulations!
* @ggwadera brought back [Freedomains.dev](https://freedomains.dev)! Deploy your apps for free and post feedback/questions on ~freedomainsdev channel.
* @h0i3, @greenc Have a prototype working for [learndatabases.dev](https://learndatabases.dev/) - PostgreSQL tutorial is live and working. If you want to learn about Postgres, feel free to do the tutorial and leave feedback at ~learndatabases.dev

----

Last 2 weeks We merged in 2 PRs. One fixes a JS3 bug (lessons API) and a refactoring PR. 

### Lesson Completion Stats

**This Sprint Sept 8 - Sept 15, 2020 (12:00am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|0|1|3|1|0|2|1|

**The person that completed js6 was @ggwadera** 

**Last Sprint Sept 1 - Sept 8, 2020 (12:00am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|2|1|1|0|0|0|0|

This sprint's contributor was just @noob!

----

Welcome to our 13 new students who joined in this sprint! @neacsuvalentin13, @sherylbee, @psha85, @salc, @billi1, @ljpjean, @nanangqq, @manmoth, @rahmonali, @userpyvs, @simplesoul, @ilovebears, @itraaqeel

Welcome to our 16 new students who joined in [sprint DJ Patil](https://github.com/garageScript/c0d3-app/wiki/Sprint-H2-2020#sept-7---dj-patil): @meybria, @py_buster, @lucas, @rp, @make209, @richardverzosa, @stainlessdroid, @hnhung123, @starliner, @klasur, @hxllxxgrxm, @meyer197, @seigey, @jerniceduncan, @mariamihab, @ming_gram

----
If anyone has feedback about c0d3.com, ideas, questions, concerns, you can send us feedback with our new feedback page: https://feedback.c0d3.com/

Read previous updates: https://github.com/garageScript/c0d3-app/wiki/Sprint-H2-2020

This sprint's lead is going to be back to @noob!

## Sept 7 - [DJ Patil](https://en.wikipedia.org/wiki/DJ_Patil)
* 1 PR - Fixes www.c0d3.com/api/lessons
* Design Docs

## August 31 - [Martin Odersky](https://en.wikipedia.org/wiki/Martin_Odersky)
* New Engineer! [Guilherme](https://www.c0d3.com/profile/ggwadera)
* No PRs

@here Yesterday we completed our sprint for c0d3.com. (This will be combined update for the past 2 sprints).

Big news! @ggwadera ( [profile](https://www.c0d3.com/profile/ggwadera) ) is joining our engineering team! He finished the curriculum and immediately [sent up a sweet PR](https://github.com/garageScript/myProxy/pull/374) to fix the security issues around freedomains.dev. If there is one engineer who could bring back freedomains.dev, it is @ggwadera 

----

Last 2 weeks We merged in 1 PRs and moved c0d3.com to the cloud! If you noticed that your chat's profile picture disappeared, its because we moved to the cloud and lost all the picture files. Our database also moved into the cloud. Woohoo!

### Lesson Completion Stats

**This Sprint Aug 25 - Sept 1, 2020 (12:00am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|0|2|1|0|0|0|1|

**The person that completed js6 was @ggwadera** 

**Last Sprint Aug 18 - Aug 25, 2020 (12:00am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|5|3|2|1|1|0|0|

This sprint's contributor was just me!

----

Welcome to our 14 new students who joined in this sprint! @c0d3, @vkyw2, @coyin70518, @veleita, @oiclid, @joko208, @longorjames, @yinkakun, @peggles, @howard2346, @devaka, @rupgala, @jlemien, @iwatobes

Welcome to our 9 new students who joined in [sprint Nachenberg](https://github.com/garageScript/c0d3-app/wiki/Sprint-H2-2020#august-24---carey-nachenberg): @zetm, @jeremyboom8, @izzyg37, @izzyg, @josgreenwell, @manila, @amazinganthony, @fenwu, @dl302

----
If anyone has feedback about c0d3.com, ideas, questions, concerns, you can send us an feedback with our new feedback page: https://feedback.c0d3.com/

Read previous updates: https://github.com/garageScript/c0d3-app/wiki/Sprint-H2-2020

## August 24 - [Carey Nachenberg](http://careynachenberg.weebly.com/)
* [Migrate to Digital Ocean](https://github.com/garageScript/c0d3-app/wiki/Migrations#8232020---localhost-to-digital-ocean)
* 1PR - User Search

## August 17 - [Yukihiro Matsumoto](https://en.wikipedia.org/wiki/Yukihiro_Matsumoto)
* 1PR - Dependabot

Release notes:

@here Last Monday we completed our sprint for c0d3.com. (This will be combined update for the past 2 sprints).

----

Last 2 weeks We merged in 6 PRs and made some nice progress on Admin Page! 

If you have stars, you will be able to see stars on your profile page next to your lesson! [For example, here is @ie6 's profile page](https://www.c0d3.com/profile/ie6)

If you have been actively giving feedback, we now have a nice UI to quickly give you admin access so you can modify c0d3 content! 
![admin users](https://user-images.githubusercontent.com/45890848/89752029-76651e80-da87-11ea-9943-16ce972562bb.png)

### Lesson Completion Stats

**Last Last Sprint Aug 4 - Aug 11, 2020 (12:00am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|1|1|1|2|0|2|0|

**Last Last Sprint Aug 11 - Aug 18, 2020 (12:00am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|0|0|2|0|1|2|2|

*note, the 2 students who completed js6 cheated so we don't have any new additions to our engineering team.*


This sprint's contributor was me and @s1kalra 

----

Welcome to our 33 new students who joined in [sprint Ada Lovelace](https://github.com/garageScript/c0d3-app/wiki/Sprint-H2-2020#august-10---ada-lovelace) and [sprint Yukihiro Matsumoto Students](https://github.com/garageScript/c0d3-app/wiki/Sprint-H2-2020#august-10---ada-lovelace) : @kalyan, @jperenia, @janybattung, @loonmaster0611, @indysaab, @deleeelelelleleeleleleletleeleleleleeeeeme, @skantipudi, @kalyan, @kalyan, @kalyan, @kalyan, @nachalaksh, @pranay_narsipuram, @spookyspooky, @natti, @spooks, @20strategy, @anggaerlangga25, @cnezin, @ccnezin, @thinkmassive, @pizza, @mksybr, @rfvisuals, @av0cad0, @camcil, @kedia, @angs0, @codemunch, @amp, @nrcopela, @didah, @lo2y, @minato, @web00, @tintin123, @saadbassi, @367139e231, @trilobyte, @dandellion_188, @karpierz

----
If anyone has feedback about c0d3.com, ideas, questions, concerns, you can send us an feedback with our new feedback page: https://feedback.c0d3.com/

## August 10 - [Ada Lovelace](https://en.wikipedia.org/wiki/Ada_Lovelace)
* Merged in 5 PRs
  * Stars on Profile Page
  * Admin Users

## August 3 - [Anthony Khoa](https://www.c0d3.com/profile/noob)
* ~~Goal: Admin Page~~
* Merged in 4 PRS
  * Admin page: lesson & challenge creation and edit.

@here Last Monday we completed our sprint for c0d3.com. 

One of our engineers is starting a full time role as a full stack software engineer at [Bitmex](https://www.bitmex.com/). Congrats @ie6 !

----

Last week We merged in 4 PRs and made some nice progress on Admin Page! 

If you are made an admin, you will now see the admin dropdown:
![admin dropdown](https://user-images.githubusercontent.com/45890848/88451681-715c6a00-ce0d-11ea-9b89-19c336628d02.png)

Our admin tool now allows engineering team to make changes to the content as feedback comes in, so please remember to send feedback / feelings to us when you have it. 

### Lesson Completion Stats

**Last Sprint July 27 - Aug 4, 2020 (12:00am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|3|1|2|1|1|1|0|

This sprint's contributor was just me.

----

Welcome this week's 8 new students, welcome! @zerias, @coolx28, @junkentriben, @rsi, @pragnya, @squeezannah, @kk, @hal9e3, @deletethisn0001, @fufufufufufufufufufufu, @eeeeemmmaaaailllllllllllllyyooooo 

(I suspect the last 3 users were fake users, please correct me if I'm wrong)

## July 27 - [Lynne Jolitz](https://en.wikipedia.org/wiki/Lynne_Jolitz)
* 5 PRs
  * New Dropdown Menu Component
  * Ability to set initial value and placeholder for MDInput Component
  * GraphQL Admin resolvers

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|1|3|0|2|2|1|0|

## July 20 - [Toru Iwatani](https://en.wikipedia.org/wiki/Toru_Iwatani)
* 6 PRs
  * Good progress on Admin Page: Middleware, GraphQL
  * Refactor resolvers to use user middleware.
  * Improvement - Student submissions now has title!
  * Testing - Match snapshots.

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|6|2|3|0|3|0|0|

## July 13 - [Grace Hopper](https://en.wikipedia.org/wiki/Grace_Hopper)
* 6 PRs
  * Better error messaging on signup flow
  * Minor code improvements - review UI, update GraphQL Types, Fix Tests, Faster review page

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|3|1|2|2|1|0|1|

## July 6 - [Bill Gates](https://en.wikipedia.org/wiki/Bill_Gates)
Last week We merged in 4 PRs! Here are some new changes that got deployed:
* Profile page launched! Type in anyone's username in the url path to see their profile status! For example, https://www.c0d3.com/profile/serniebanders 
* 2 new components - FailCard + MDInput. If you are reviewing solutions (Thank You for doing that), you should see a preview button. Write your review in markdown and click on preview to see what it looks like!

### Announcements
* Our engineering team will be holding a Town Hall every Monday 7pm PST (starting July 13, 2020) to take your feedback about c0d3.com platform on how it can improve, answer questions you have, etc. 
* We have 2 new students joining our engineering team, congrats @noob and @serniebanders for finishing all the challenges up to JS6!
* Engineering to start doing daily updates.

### Lesson Completion Stats

**Last Sprint June 30 - July 7, 2020 (12am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|5|4|3|6|1|1|0|

## June 29 - [Brad Fitzpatrick](https://en.wikipedia.org/wiki/Brad_Fitzpatrick)
* 2 MRs Merged. Refactoring with better types. 
* [Youtube Channel - c0d3 curriculum](https://www.youtube.com/playlist?list=PLpFYyVwjrJ16eu_f_SlIrhcEMbi4GLCvv)
* Anthony finished JS0-JS6

### Lesson Completion Stats
**This Sprint June 23 - June 30, 2020 (12am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|4|6|5|2|1|0|1|

## June 22 - [Brendan Eich](https://en.wikipedia.org/wiki/Brendan_Eich)
Last week We merged in 8 PRs! Here are some new changes that got deployed:
* Backend for the profile page so you can see other student's progress.
* New workflow to automatically [generate TypeScript Types from GraphQL TypeDef](https://graphql-code-generator.com/)
* Bug fixes & Improvements - Alert Flicker, Awesome loading, profile page, link to profile page.

### Lesson Completion Stats

**This Sprint June 16 - June 22, 2020 (12am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|5|9|9|3|2|1|0|

Want to run your own stats? API for anyone interested: https://stats.a0d3.com/

This sprint's contributors are @coltonje95 @noob101 

@coltonje95 added a video of himself adding a feature to c0d3.com: https://www.youtube.com/watch?v=EQqu4hNmfz4&feature=youtu.be&t=75

## June 15 - [Michael Dell](https://en.wikipedia.org/wiki/Michael_Dell)
* 7 Pull Requests
  * Profile Page
  * Themed components
  * Bug fixes - correct notifications for `createSubmission`, UI content changes, refactoring
Last week We merged in 7 PRs! Here are some new changes that got deployed:
* New profile page to see your progress! Visit https://www.c0d3.com/profile/me to get a holistic view of your progress.
* Themed components for better UI consistency and developer experience.
* Bug fixes: Correct `createSubmission` notifications, UI, refactor and remove bad code.

A few students expressed interest in stats, so there are some stats:

### Lesson Completion Stats

**Since beginning of c0d3**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|197|102|70|40|24|21|9|

**This year Jan 1, 2020 (PST) - June 15**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|67|34|23|12|5|11|3|

**Last Sprint June 9 - June 16, 2020 (12am PST)**

|js0|js1|js2|js3|js4|js5|js6|
|--|-|-|-|-|-|-|
|17|10|6|3|0|0|0|

Want to run your own stats? API for anyone interested: https://stats.a0d3.com/

Want to see graphs of these data? We added a few to [a shared google sheets](https://docs.google.com/spreadsheets/d/1zyqa44shcGob6PeSxkdgk0e5xS_5ZeFgZ5gdLON88k8/edit#gid=0), feel free to add / modify as you wish.

## June 8 - [Vint Cerf](https://en.wikipedia.org/wiki/Vint_Cerf)
* Posted about [c0d3 on HN](https://news.ycombinator.com/item?id=23418796) - 200+ points, front page for about 19 hours and about 20k traffic.
* User cross [posted it to reddit](https://www.reddit.com/r/learnjavascript/comments/gwz94v/c0d3_a_free_interactive_site_to_learn_js_full/)
* 819 new accounts created
* 13 PRs merged in
  * Teacher Page - View, Approve, Reject submissions
  * [`/contributors` Page](https://www.c0d3.com/contributors)
  * Analytics with [posthog](https://posthog.com/)
This week, we also posted about [c0d3.com on HN](https://news.ycombinator.com/item?id=23418796). Front page for 19 hours. 

## June 1 - [Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee)
11 PRs Merged!
* New signup flow with email
* Reset password functonality
* Favicon
* Alerts
* Dev
  * Storybook code samples
* [CLI Tool v2](https://www.npmjs.com/package/c0d3)
* Analytics - Posthog and Sentry

## May 25 - [Dan Abramov](https://overreacted.io/)
* 5 Merged PRs
* Can see how many submissions are pending
* Bug fixes and big PR merge

-----

# Introduction
Kickoff - 11/18/2019  
Weekly Sprints, Mondays at 9.00PM. Holidays are no Exceptions.  
Sprint names after coding languages  
909 Students  
9 actives  

# Goal
Launch c0d3.com for public beta.

# Milestones
* [FreeDomains - 12/29/19](https://freedomains.dev)
* [MyProxy - 12/24/19](https://dev.to/wolfy64/myproxy-how-to-easily-setup-free-ssl-on-your-server-1j8f)
* [Library Meetup Group - 12/12/19](https://www.meetup.com/San-Jose-C0D3/members/?sort=join_date&desc=true)

# END - May 18, 2020
TODO: Written Summary of the past 26 sprints.

---
# Rest / Wrapup Week
* 4 Prs Merged in
  * Progress bar for student progress
  * Link to chat in nav and intro card

# [Z Notation](https://en.wikipedia.org/wiki/Z_notation) - May 11
* 2 PRs
  * Sentry and Error logging
  * UI components for Profile image and user info

# YAML - May 4
* 10 PRs merged in
  * Migrate Apollo Client to use v2 server
  * Logging Module
  * Bug fixes - Login / logout
  * Show code review
  * Show lesson progress
  * Profile page components
* Guess - How many requests will hit `/graphql` endpoint?
  * ~~Herman - 9000~~
  * ~~Sahil - 25000~~
  * ~~Song - 2000~~
  * ~~Rahul - 1499~~
  * ~~Colton - 1000~~
  * ~~Michael - 7500~~
  * Alexis - 5000
  * ~~David - 1500~~
Real count: 5980 for `/graphql`, 3252 for `/session`

# XML - April 27
* Goal - Backend Complete, Lesson Page Complete
* 14 PRs Merged
  * [Dev] - Challenge Diff
  * Backend 
    * signin / signup
    * Session
    * Lessons
  * Lesson Page
    * View submissions
  * Fix Firefox Rendering Bug (Button off bottom)

# [Webassembly](https://webassembly.org/) - April 20
* 17 PRs Merged
  * [Dev] - Use GraphQL Queries with `withQueryLoader`. [Example](https://github.com/garageScript/c0d3-app/blob/master/pages/curriculum/%5Blesson%5D.tsx#L51)
  * [Dev] - New Link Component. [Example](https://github.com/garageScript/c0d3-app/blob/master/components/AppNav.tsx#L34)
  * [Dev] - New User Session Context (Using React Context). [Example](https://github.com/garageScript/c0d3-app/blob/master/pages/index.tsx#L9)
  * UI Issues
  * Markdown for Challenge & Descriptions
  * Faster Page loads with proper linking
  * Started graphql backend in NextJS
  * Username in nav bar

# [VimScript](https://en.wikipedia.org/wiki/Vim_(text_editor)#Vim_script) - April 13
* 5 PRs merged!
  * Dynamic active challenge selection
  * Challenge title card shows state
  * SVG bug
  * Coverage Threshold

# [UnrealScript](https://en.wikipedia.org/wiki/Unreal_Engine#UnrealScript) - April 6
* Migrated www.c0d3.com to v2.
* 6 Prs merged
  * Curriculum page shows number of submissions to review
  * Lesson page shows dynamic challenges
  * Signup functionality works
  * Correct links
  * Back to 100% code coverage!

# Typescript - March 30, 2020
* 6 Prs merged
  * Curriculum page displays correct status, allows users to go to lesson doc
  * Curriculum page displays the correct lesson that users are on
  * Submission Cards component complete
  * Cross site credentials - working on all browsers
* [New Engineering Best Practices](https://github.com/garageScript/c0d3-app/wiki/Engineering-Practices#development)

# Swift - Mar 23, 2020
* 2 Prs merged
  * Working curriculum page with production user data in v2

# Rust - Mar 16, 2020
(we skipped Q because there are no good languages starting with Q)
* Library Program Cancelled
* 1 Pr merged
  * [V2 Login page](https://v2.c0d3.app/login) has validation and logs you in!
* [New Project - Database Creation](https://github.com/garageScript/databases/wiki)

# Python - Mar 9, 2020
* 8 PRs Merged!
* Curriculum Pages Complete
  * https://v2.c0d3.app/curriculum/0
  * https://v2.c0d3.app/curriculum

# Ocaml - Mar 2, 2020
* 3 PRs Merged
* [Curriculum Page Updates](https://v2.c0d3.app/curriculum)  

# [Nim](https://news.ycombinator.com/item?id=21053140) - Feb 24, 2020
* 5 Merge Requests
* New Page- [curriculum page](https://v2.c0d3.app/curriculum) 
* 100% Code Coverage
* Apollo Client setup to send graphQL requests and hydrate components with data.
* NEW MEMBER! [Alexis Ortiz Ojeda](https://github.com/aortizoj15)

Main Accomplishments:
* Apollo Client Setup
* [Development Docs Setup](https://github.com/garageScript/c0d3-app/blob/master/docs/developmentSetup.md)

# Matlab - Feb 17, 2020
* [Complete backend research](https://github.com/garageScript/c0d3-app/wiki/Architectural-Decisions) - address potential scalability issues.
* New Pages! [login page](https://v2.c0d3.app/login) / [signup page](https://v2.c0d3.app/signup)
* Updated navbar component
* 100% Code Coverage
* [Proof of concept serverless graphql backend with next.js](https://github.com/garageScript/c0d3-app/pull/35/files)

Main Accomplishments:
* Complete backend research
* login / signup page
* navbar component

#### Stats: 
Last week we saw **8 new user** accounts:  
We saw **76 submissions**. 

# Lisp - Feb 10, 2020
* 10 Merged Requests

Main accomplishments are:
* Landing Page complete
* Login architecture and scalability decided (docs will come)
* Development workflow - testing setup, CI/CD.

#### Stats: 
May have errors, calculated Wednesday 11am instead of Monday 10pm. 37 hours delay.
Last week we saw **15 new user** accounts:  
We saw **79 submissions**. 


# Kotlin - Feb 3, 2020
Our Eng Team has been hard at work and just Completed **Sprint Kotlin**
[Read Update](https://git.c0d3.com/song/c0d3/-/wikis/Sprints-Code-(2019-H2))
* 1 Merged PR
* Landing Page Nav Bar created

[v2 website: https://v2.c0d3.com](https://v2.c0d3.app)

Main debate last week was choosing a CSS standard to follow. We went back and forth between [native CSS Grids](https://github.com/garageScript/c0d3-app/pull/11), [JSX styling](https://github.com/garageScript/c0d3-app/pull/10/files), and ultimately decided on [Bootstrap and custom sass variable overwrites](https://github.com/garageScript/c0d3-app/pull/12/files) for customization.

### Stats: 
Last week we saw **20 new user** accounts:  
If you are new, welcome! Please ask questions if you get stuck!

We saw **84 submissions**. For those students who stepped up and reviewed student submissions, THANK YOU for helping and please follow up to make sure students understand your comments. 

Next Sprint: Lisp 2/10/20

# JavaScript - Jan 27, 2020
* Accomplishment - Main app setup
  * 4 PRs Merged - EsLint, Storybook, NextJS, Testing Setup
* Designs received - https://scene.zeplin.io/project/5e19606fd539a701e62f9d70

# [Io](https://en.wikipedia.org/wiki/Io_(programming_language)) - Jan 20, 2020
### Conclusions from Research
Goal - Leverage framework as much as possible instead of mixing a bunch of tools all together.
* Next.js
  - Great routing setup, easy deployment.
  - Includes styled components
* Jest for testing (Snapshots)
* Language - TypeScript
Repo: https://github.com/garageScript/c0d3.com/pulls

# Haskell - Jan 13, 2020
Goal: 
1. Evaluate technologies: (zeit.co & next.js & Gatsby.js)
   - Alternative: deploy to DigitalOcean + use DO Postgres hosted DB.
1. Test and increase code coverage
2. ~~Put codebase on Github!~~
3. Post weekly updates (Who passed JS0, JS1, etc)
* 0 MRs Merged
* Gitlab Commit Conference
* SourceGraph Integration
* Planning

### TODO
* Technical Decisions
  * Next.js
  * Tailwind.css
  * [StoryBook](https://storybook.js.org/docs/basics/writing-stories/)
  * Prepare react testing libraries for writing component tests
* Design Spec (Design Specifications for new designs)
* Review [authentication design doc](https://github.com/garageScript/c0d3/wiki/Login---Register-Wiki)

### Questions to answer
* TypeScript with React (should we?)
* PropTypes with React?

# Go - Jan 6, 2019
Goal: Integration + Unit Test
* 6 MRs Merged
* Started Unit Tests
* Ability to delete users on waitlist
![Screen_Shot_2020-01-06_at_5.56.26_PM](uploads/bd9b6f9fd1bfb435ed385f762bf33b3d/Screen_Shot_2020-01-06_at_5.56.26_PM.png)

## Retro
1. Be bold! Make big changes!
2. Daily Standups

# Fortran (MILESTONE) - Dec 30, 2019
MYPROXY Launched, freedomains.dev also launched.

# Elm - Dec 23, 2019
Goal: LAUNCH MY_PROXY
(No Sprint because we were trying to launch)

# Dart - Dec 16, 2019
Goal: LAUNCH MY_PROXY & Launch Library Meetup
* 9 Merged PRs (2 community contributions):
> [Clear Logs](https://github.com/garageScript/myProxy/pull/334)  
> [Caching](https://github.com/garageScript/myProxy/pull/332)  
> [Download Logs](https://github.com/garageScript/myProxy/pull/325)  
* [Launched Library Meetup](https://www.meetup.com/San-Jose-C0D3/members/?sort=join_date&desc=true)

## Retro
* Continue Daily Stand-ups

# C - Dec 9, 2019
Goal: LAUNCH MY_PROXY & Launch Library Meetup
## Accomplishments (myProxy)
* 6 Merged PRs:
> [Refactored status API](https://github.com/garageScript/myProxy/pull/324)  
> [Website update bug](https://github.com/garageScript/myProxy/pull/320)  
> [Mapping Cache for Performance](https://github.com/garageScript/myProxy/pull/319)
> [REST url fix](https://github.com/garageScript/myProxy/pull/318)  
> [Remove edit functionality](https://github.com/garageScript/myProxy/pull/317)  
> [Support Websocket](https://github.com/garageScript/myProxy/pull/314)  
* Installed `myProxy` on c0d3.com, themindfulpug.com, ppmuse.com 
* 4 Remaining Launch Blockers for myProxy
* Setup c0d3.com Library Meetup group
* [ML Lesson Wrap up for JS4](https://www.notion.so/garagescript/ML-Project-Supplier-Inc-725ba8f83d6542938ad796cbb0276f2c)

## Retro
* Try to ask questions in chatroom instead of 1-1, if possible. This way, everyone can help and learn from each other.
* Start daily standups. Before 10am, post:
> What you worked on yesterday,   
> what you plan to work on today,  
> and blockers / stuff you are unsure about.

# Basic - Dec 2, 2019
GOAL: LAUNCH MY_PROXY!
## Accomplishments
* 3 Merged PRs
* 12 Remaining Issues: https://github.com/garageScript/myProxy/issues

## Released (MyProxy)
* Update start script `npm run start:myProxy`
* `.gitignore` default added to every new repository (domain)
* Bug: Proxy root domain correctly.

# Ada - Nov 25, 2019
## Accomplished 0
* 1 open PR

## Retro N/A
* Login / SignUp