# Welcome to Development Setup!

If you are reading this you are ready to contribute to c0d3.com!

To begin we will need to set up the code base on your own machine. To do this we will be creating a copy of the **c0d3** [GitHub repository](https://github.com/garageScript/c0d3-app).

## Prerequisites

- [Yarn](https://classic.yarnpkg.com/en/)
- [Node Version 10](https://nodejs.org/en/)

## Installation

![forkExample](https://i.ibb.co/F83LNZx/fork-Example.png)

1. Click on the button in the top right corner with the text `Fork` to create a copy of this repository.

   * ![cloneExample](https://i.ibb.co/Gc26fMK/clone-Example.png)

   * **Notice** in the top left corner of the screenshot above that it states that the repository was forked from garageScript/c0d3-app

2. Click on the "Clone or download" green button and copy the `ssh` or `https` url.
3. Navigate to your terminal and clone: `git clone url-goes-here`
4. After cloning, you will want to change the current directory to the `c0d3-app` folder that was created.
5. `yarn install` to install all of the dependencies needed to run the app.
6. Get `MAILGUN_API_KEY` from Credentials channel in Chat. **Do not commit this API key or share it outside c0d3.**
7. `PORT=3000 MAILGUN_API_KEY=<<YOUR_MAILGUN_API_KEY>> yarn run dev` to start our application locally. You can now navigate to [http://localhost:3000/](http://localhost:3000/) in your browser and you will see the application.
    * To specify your own development backend service you must run your app with `SERVER_URL` env variable. 
      * Example: `SERVER_URL=http://localhost:8083 yarn run dev`
      * Default backend currently: https://backend.c0d3.com.

### You are now all setup on your machine! Keep up the great work and thank you for your contributions 👍