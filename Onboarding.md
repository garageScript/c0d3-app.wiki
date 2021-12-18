# Getting Started

# Engineering

* Follow this beautifully written [development setup](https://github.com/garageScript/c0d3-app/wiki/Development-Setup) guide. Please update if any information is outdated.

# Best Practices
## Testing
A list of tips for you!
### Front-End
* When writing tests, please write out the actual changes instead of `toMatchSnapShot()`. If we get lazy and use `toMatchSnapShots` all over the place, our tests slow down significantly and when we update a common component like the `AppNav`, there would be hundreds of snapshots to update.
* Before building a component, please check the storybook (LINK PLEase) to reuse existing components!