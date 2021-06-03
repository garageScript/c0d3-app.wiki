# SPRINT C0D3 ENGINEERS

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
  * Host lesson docs on c0d3 instead of notion
  * Domain name / server (1 year) gift to students who gets pass JS4
    * DO's API -> create a server instance for students who complete JS4
    * Registrar (DNS) API -> buy domain names
  * Email / notification problem
    * Segment users - JS0, JS1, JS2... JS6
  * Add user testimonials on front page

### Potential features:
 * API `/auth` will look at the cookie or off token header and send back user information. Challenges: Express-Session is only enabled on `api/graphql`. We need to turn off CORS for this route to enable access for c0d3.com students. 
 * Have CLI check latest version against npm repository


## June 6 - Sprint Durian: Hosted by Song 
* Send emails with AWS SES
* Discord OAuth Integration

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
  


