# Design Docs
Design documentation. Need to figure out why you need one? [Read about Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)

# Stars Component
This component is supposed to give students an opportunity to give a star to a mentor who helped them throughout the lesson. When a student completes a lesson, they will get a chance to thank someone who have mentored them. 

The goal of this feature is to promote a culture of helpfulness, where students who take the time out to review others gets a chance to be recognized for their efforts.

## User Experience
There are user experiences from 2 perspectives, the student and the mentor.

### Student
Lesson Completion - Upon user completion, a Modal should show up. User selects a person to receive the star and writes a reason why. 

![Screen Shot 2020-07-30 at 10 36 52 AM](https://user-images.githubusercontent.com/686933/88955380-b0951b80-d250-11ea-8c0e-1561d2097b51.png)

* Todo
  * User Search GraphQL - takes in 2+ characters, returns a list of users that matches the username / name
  * Get Users Who completed a lesson - given a lesson id, return a list of usernames, name, and id of users who have completed the lesson.
  * UI Components
    * Modal, User Card (reuse profile card or create own), User Search component.
    * Filter out self.
    * After giving star confirmation
* Give Star GraphQL Mutation - give star to user for a particular lesson.
  * Make sure to update mattermost chat to update chatroom.

After sending a Star, users should see the comment they've written and an option to change it (no UI mockups, best effort)

![Screen Shot 2020-07-30 at 10 42 24 AM](https://user-images.githubusercontent.com/686933/88955933-7c6e2a80-d251-11ea-94a4-e68ccb156bbe.png)

* Todo
  * student - app query would need to include stars given to others (to be displayed on lesson page)

### Mentor
When someone receives a star, the chatroom will be updated that someone has received a star.

Mentor's profile page should show a list of all the stars received. 

**Ignore the bravo section**
![Screen Shot 2020-07-30 at 10 40 29 AM](https://user-images.githubusercontent.com/686933/88955729-2b5e3680-d251-11ea-8b21-fe4b51376d64.png)

* Todo
  * Update GraphQL for APP query to send back stars for each lesson.
  * (UI) Display number of stars to next to each lessonid, and total stars.
  * User profile query would need to include stars received for the user

## Steps
A list of todo action items. 
* Setup the correct relationships for Stars in the database -> ```dbload.ts```
  * Star table should have `to`, `from`, `comment`, `lessonId` columns.
* Setup Graphql resolvers/mutations that we would need:
  * getStars - new Mututation to create a stars column in the database.
    * this mutation would need to update mattermost channel
* UI/UX for Stars feature.
  * New reusable modal component for giving stars
  * Show star given in the lesson page (last challenge).
  * Show stars received in profile page.
    * clicking on a star in the profile page should show a modal of the text that user wrote (if any).

## Research

### Database
1. Currently in ```helpers/models/Star.ts``` - The Star types don't match up with the model that is implemented
2. After fixing the types, add the correct relationships in ```dbload.ts```
   * i.e. ```Star.belongsTo(User, { as: 'student' })``` and ```Star.belongsTo(User, { as: 'mentor' })```

### Graphql/Resolvers
1. Setup a query for all the users that have passed a specific lesson so the user can give a star to his/her mentor. Don't query all the users in the database.
   * i.e. ```getLessonMentors()``` -> Should take in only lessonId as an argument
2. Setup a mutation so that user can assign a star to their mentor. The mutation should take care of all the following:
   * Assign star between the student and mentor and save it into the database
   * Update Mattermost lesson channel by emitting a message such as ```@noob received a star!```
   * Mutation -> ```giveStar()``` -> Should take lessonId, comment, userId, and mentorID as arguments

## UI/UX
Currently on when you complete a lesson, there is a Challenges Completed Card that shows up with a button option of giving a star to a mentor.
When User clicks on the ```Give Star``` button, the following should happen:

1. A modal shows with an input box, an area where the user can see all the people who have passed that lesson, a feedback component, and a submit button.
2. When user starts typing in the input box, it should filter through the mentor list and find the correct one. [Example](https://app.zeplin.io/project/5e19606fd539a701e62f9d70/screen/5e44ed551858a5b453e44448)
3. There should be an ```onmouseover```/```hover``` effect when user is selecting his/her mentor [like this.](https://app.zeplin.io/project/5e19606fd539a701e62f9d70/screen/5e44ed551858a5b453e44448)
4. After selecting the mentor, the user should have an option to leave feedback for their mentor inside the feedback component.
5. Then user can click on submit and a thank you message should pop up acknowledging the star has been given. [Example](https://app.zeplin.io/project/5e19606fd539a701e62f9d70/screen/5e44ed5557b4ff8a25025e1f)

---

# Admin
Admin page for setting user permissions, managing the platform

## Overall tasks that needs to be done for admin page:

1. Add middleware for all graphql requests coming in to populate `req.user`.
2. Refactor all code [like this](https://github.com/garageScript/c0d3-app/blob/4367952888c6e7a99c19f1e9a9d4f8de596149fc/graphql/resolvers.ts#L42) to simply check `if (!req.user) `....

## Admin Resolvers

Applies to all resolvers - Reject request if `!req.user.isAdmin`

1. Query for all users in the db
2. `setAdmin` Mutuation to make a user an admin 
3. Mutation to create new lesson
   * update existing lesson
4. Mutation to create new Challenge for a lesson
   * update existing challenge
5. Update (existing) alerts Mutation - check for admin status.

## Admin UI Pages
1. `/admin/users` - View all users and make them admin / not. 
   * Nice to have: filter by admin vs non-admin / input search for username filtering
2. `/admin/lessons` - View all lessons, ability to select lesson and update its corresponding challenges.
3. `/admin/alerts` - View all alerts, ability to create / delete alerts.

## Undecided
1. delete lesson -> corresponding challenges must be deleted as well?
   * corresponding `UserLesson` as well?
2. delete challenge -> corresponding submissions must be deleted as well?