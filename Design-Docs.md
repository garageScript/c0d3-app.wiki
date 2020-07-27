# Design Docs
Design documentation. Need to figure out why you need one? [Read about Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)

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