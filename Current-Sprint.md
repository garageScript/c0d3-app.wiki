* IDEAS!
  * See completed submissions from profile - browse other people's submissions
  * Solution discussion board ? (like leetcode problem discussion).
  * Grading rubric - Guidelines to encourage more students to review
  * upgrading the bootstrap v5 and nextjs v12 are going to be two important updates that currently have blocking issues. Bootstrap needs class name migrations and next requires getting rid of the babel config file and fixing some issue with our apolloClient script not working for server side generation

Carry over- 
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