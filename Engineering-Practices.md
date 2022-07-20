# Intro
Best practice to follow for the engineering team

# Development
* All of your commits **must be** tagged with an issue number. If your commit fixes / resolves an issue, make sure it says in your commit. For example: 
  * `git commit -m 'close #42 - adds username validation for length'`
* You must break down an issue into multiple PRs if the issue is complex.
  * `git commit -m 'update #42 - creates new service function to create login session'`
* Don't have huge PRs -- if you are making a component for example, then make that component and its accompanying stories for one PR, and implement it onto the website for the next PR.
* Do not lower 100% Code Coverage
* Do not use `a` anchor tags unless it is to a different domain. Must use `Link` component for client-side rendering.
* Frontend - When creating new routes, always use lowercase. Don't use camel case since the route can be case-sensitive (i.e. use `https://www.c0d3.com/sendemail` instead of `https://www.c0d3.com/sendEmail`)
* Storybook - If you build a reusable component, please create a component with all the possible states in your component, so other devs know how to use that component.
* In the backend - On invalid responses, always throw. [Example signup resolver](https://github.com/garageScript/c0d3-app/pull/170/files)
* GraphQL - use `yarn generate` when modifying code inside the */graphql/* folder to generate TS code to be used with GraphQL front-end
  * Local server must be running on port 3000
* On front end, instead of using throw, use [Sentry.captureException](https://docs.sentry.io/platforms/javascript/usage/) instead.
* On the back end, use the internal logger function to log the error to sentry
* Create a Design Doc for any large or complex issues or features. Need to figure out why you need one? [Read about Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/). [List of design docs](https://github.com/garageScript/c0d3-app/issues?q=is%3Aopen+is%3Aissue+label%3A%22Design+Doc%22)
* Before merging a package that affects the UI such as Bootstrap, go through the live preview Vercel generates to ensure everything looks good.

# FrontEnd
* Before building a component, please check the [storybook](https://deploy-preview-1430--youthful-thompson-448332.netlify.app/) to reuse existing components!
* Accessibility
  * [Use proper headings](https://webaim.org/techniques/semanticstructure/#contentstructure) 

## React
* [If you don't have children, please do one self-closing tag](https://reactjs.org/docs/jsx-in-depth.html)

## CSS
* Use [variables](https://github.com/garageScript/c0d3-app/blob/master/scss/__variables.module.scss) in your CSS instead of [hard coded values](https://github.com/garageScript/c0d3-app/pull/1989/files#r900925571). The first benefit of using variables is that if we need to change the background or text color of the page, we just change the variable (a lot of sites do holiday themeing). Another benefit is that it prevents us from getting to a place where we have different colors for the same text. 
* **Do NOT** Copy auto-generated CSS from the design tool, because it includes a lot of unnecessary properties that are already set by default. Copying auto-generated CSS will cause our CSS to be very bloated and unmanageable. [Example](https://github.com/garageScript/c0d3-app/pull/1989/files#r900926248)
* Padding and margins for CSS should use `px` so that UI elements look consistent across all devices and screen sizes. [Example of the wrong usage](https://github.com/garageScript/c0d3-app/pull/1989/files#r900925224) 
* CSS classnames - follow [BEM Syntax](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/). In a nutshell, `.block--modifier__element`
  * Examples: `.person--female__hand` and `.person__hand--left`

# Testing
* when you run `npm run test`, there's a column called `Uncovered Lines` that tells you which lines are not tested
* When writing tests, please write out the actual changes instead of `toMatchSnapShot()`. If we get lazy and use `toMatchSnapShots` all over the place, our tests slow down significantly and when we update a common component like the `AppNav`, there would be hundreds of snapshots to update.
  * Example of [what you should not do](https://github.com/garageScript/c0d3-app/blob/master/__tests__/pages/admin/users.test.js#L66). In that example, it takes snapshots repeatedly to ensure search filters are working. Instead, selecting the results and expecting the number of results to be X is better.
* _Always_ use [expect.assertions](https://jestjs.io/docs/expect#expectassertionsnumber) to verify that all the assertions (e.g, `expect(1).toBe(1)`) are called during a test.
  * If async code is being used, there's only one assertion, and the assertions count is more than 1. Use [expect.hasAssertions](https://jestjs.io/docs/expect#expecthasassertions).

# Learning
* [Setup GraphQL backend in NextJS](https://blog.logrocket.com/building-a-graphql-server-in-next-js/)
* [Example React Context PR](https://github.com/garageScript/c0d3-app/pull/138/files?file-filters%5B%5D=.js&file-filters%5B%5D=.ts&file-filters%5B%5D=.tsx) 
* [How to do a code review](https://google.github.io/eng-practices/review/reviewer/)