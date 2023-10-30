Looking for previous sprints? [Click Here](https://github.com/garageScript/c0d3-app/wiki/Previous-Sprints) for sprints held before Mar 20, 2023

Hosting a sprint? [How to host a sprint](https://github.com/garageScript/c0d3-app/wiki/How-to-host-sprint-meetings)

# Current sprint cycle

## Weekly Sprint - October 30 — Sly
 - Updated **10** dependencies
 - Fixed an issue with freedomains where students weren't able to add their ssh keys


## Weekly Sprint - October 23 — Sly
 - Updated **5** dependencies
 - A new updated [How to update content](https://github.com/garageScript/c0d3-app/wiki/How-to-update-content) page


## Weekly Sprint - October 16 — Sly

## CHANGES
 - Updated **5** dependencies
 - [Solutions will have to pass the tests before they can be submitted](https://github.com/garageScript/curriculum/pull/401)

## Weekly Sprint - October 09 — Sly

### CHANGES
 - Updated **17** dependencies
 - [Deleted files will no longer show in the submissions](https://github.com/garageScript/c0d3-cli/pull/79)

## Weekly Sprint - September 24 — Sly

### CHANGES
 - Updated **11** dependencies

## Weekly Sprint - September 18 — Sly

### CHANGES
 - Updated **10** dependencies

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