# Getting Started
* Your first step at any new company you join as an engineer is to **improve documentation**. Starting from here, try to read through the relevant documentation and set up your codebase. When you get stuck, ask for help and **then edit and improve the document you are reading** to make it easier for the next engineer that joins. 
  * > **PRO TIP** - You should always be improving documentation, no matter who wrote the original document, no matter how new you are, no matter how pro you've become.
* Made a contribution? [Let all contributors bot know](https://allcontributors.org/docs/en/bot/overview)

# Engineering
* Read [A Request Journey](https://github.com/garageScript/c0d3-app/wiki/A-request-journey) to get an understanding of what happens behind the scenes when you used c0d3.com. It should help you get an overview of the codebase.
* Setting up the codebase: Follow this beautifully written [development setup](https://github.com/garageScript/c0d3-app/wiki/Development-Setup) guide. 

## Responsibilities
* [Review Pull Requests](https://github.com/garageScript/c0d3-app/wiki/Onboarding#reviewing-pull-requests) - Always help your teammates out by reviewing pull requests
  * Keep our codebase updated and protected by [updating libraries via dependabot](https://github.com/garageScript/c0d3-app/wiki/Dependabot)
* Attend [weekly sprint meetings](https://github.com/garageScript/c0d3-app/wiki/Current-Sprint) - If a time is inconvenient for you, feel free to propose alternatives!
* Please continue reviewing submissions, especially JS5 and JS6! All js6 submissions can only be reviewed by the engineering team.
* Before starting a big feature or a big change, please write a design doc to **document why the change is needed** and **how you plan to execute the change**. Also, it would be helpful to link to any documentation for the research you have done. Create an issue and label it `design doc`. [List of previous design docs created thus far](https://github.com/garageScript/c0d3-app/issues?q=is%3Aopen+is%3Aissue+label%3A%22Design+Doc%22) 
  * [Read about Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)
  * Common headers you may want to consider when writing your design docs: `Problem`, `Architecture Changes`, `Subtasks`, `Research`.

### Reviewing Pull Requests
Like reading and updating documentation, reviewing pull requests is something you should do from the beginning of your engineering career to the end of your engineering career. When you first join a team, reviewing your teammate's existing pull requests could help you quickly familiarize yourself with what your teammates are working on and gives you a good opportunity to ask questions. **Please ask questions** when you have questions about the pull request! 

c0d3 team requires **2 engineering approvals** and **passing CI/CD builds** before a pull request can be merged in.

Dependabot will send us pull requests every time there are package updates to make sure all of our libraries are up-to-date. Make sure to stay on top of dependabot pull requests and help us merge in package updates by [following this doc](https://github.com/garageScript/c0d3-app/wiki/Dependabot) 

Note:
   - Please make sure to test if the live preview of the pull request is working correctly before approving/merging

# Best Practices

## Git

- To pull a branch from another contributor's repo
  - `git remote add user_name git@github.com:user_name/repo_name.git`
  - `git fetch user_name`
  - `git switch -c name_for_their_branch user_name/their_branch`


## Pull requests

- Each contributor must merge their own PRs unless it's an urgent bug fix.
  - Benefits
    - Every engineer takes ownership of their own readiness/pull requests
    - Avoid potential mishaps (where a Do Not Merge flag was forgotten to be placed and PR gets merged in before its ready)

## Testing
A list of tips for you!

### General

* _Always_ use [expect.assertions](https://jestjs.io/docs/expect#expectassertionsnumber) to verify that all the assertions (e.g, `expect(1).toBe(1)`) are called during a test.
  * If async code is being used, there's only one assertion, and the assertions count is more than 1. Use [expect.hasAssertions](https://jestjs.io/docs/expect#expecthasassertions).

### Front-End
* When writing tests, please write out the actual changes instead of `toMatchSnapShot()`. If we get lazy and use `toMatchSnapShots` all over the place, our tests slow down significantly and when we update a common component like the `AppNav`, there would be hundreds of snapshots to update.
  * Example of [what you should not do](https://github.com/garageScript/c0d3-app/blob/master/__tests__/pages/admin/users.test.js#L66). In that example, it is taking snapshots repeatedly to make sure search filters are working. Instead, it is better to select the results and expect the number of results to be X.
* Before building a component, please check the [storybook](https://deploy-preview-1430--youthful-thompson-448332.netlify.app/) to reuse existing components!
* CSS classnames - follow [BEM Syntax](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/). In a nutshell, `.block--modifier__element`
  * Examples: `.person--female__hand` and `.person__hand--left`
* Accessibility
  * [Use proper headings](https://webaim.org/techniques/semanticstructure/#contentstructure) 