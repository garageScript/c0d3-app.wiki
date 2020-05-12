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


---
# Rest / Wrapup Week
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

* Launch blockers?
  * Confirm Email - When signup happens, send confirmation email with token.
    * [email bootstrap](https://bootstrapemail.com/#features).
    * [Send with mailgun](https://mailgun.com)
  * Reset password - When user clicks on reset password, send reset password email with token.
  * Change password - Send user a reset password link.
  * Change Username
  * Profile
  * Analytics with [posthog](https://posthog.com/)
  * `/contributors` - LinkedIn, Resume, Link to github contributions. [Profile image section](https://app.zeplin.io/project/5e19606fd539a701e62f9d70/screen/5e44ed56cf17278c82cb6c34)
* Punt for next round
  * Stars
  * Teacher View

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