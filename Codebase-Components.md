# Introduction

This page documents how the repo was setup initially and the fundamental changes made to it over time. Readers would be able to understand how the codebase was setup.

[Very first pull request](https://github.com/garageScript/c0d3-app/pull/2) that sets up the repo. This was the [nextjs typescript](https://nextjs.org/docs/basic-features/typescript) default.

# Components

* [Storybook](https://github.com/garageScript/c0d3-app/pull/4) - Pull request that sets up [storybook](https://storybook.js.org/) for the repository to document our UIs.
* [Jest for typescript](https://github.com/garageScript/c0d3-app/pull/7/files) - Pull request that sets up our testing suite using jest and typescript. Typescript is necessary because even though tests are written in JS, the components are imported in typescript.
