## Summary

- I took on [issue #242](https://github.com/garageScript/c0d3-app/issues/242) as easy opportunity to get acquainted with the code base
- It appeared that the fix was to simply render/return a space from `ReviewCount` in the odd case where the GraphQL query in that component returned an `undefined` or falsey `data` property

  - For example

    - Previously, when the `'GET_SUBMISSIONS'` query in `ReviewCount` returned an object with an `undefined` `data` property, the component returned/rendered `null`
    - This `null` value was then rendered between the `'Review'` and `'Submissions'` text in the `ReviewButton` component, leading to the condition reported in the issue: a button with text `'ReviewSubmission'`
    - Returning a space in place of `null` appeared to be a simple solution

- Examining the return statements in `ReviewCount` revealed two cases where `null` is returned

  - When the prop `shouldNotGetCount` is truthy
  - When the `data` property returned by the `'GET_SUBMISSIONS'` query is falsey

- A search of the code base reveals that the `shouldNotGetCount` property is only used by storybook for `LessonCard`'s `withCompleted` story
- Based on the name of the story, I expected to see a story component that looks like a `LessonCard` in the actual application for the case where a user has completed the lesson
- Instead, the story component rendered a button with the text `'ReviewSubmission'`
- From what I understood at this point, it seemed that the `shouldNotGetCount` prop had no purpose in the application and should be removed
- After removing the prop and updating the `LessonCard` snapshot, the `storyshots` test failed with an error indicating that Storybook did not have access to the Apollo client
- Based on these results, it appears that the only purpose of `shouldNotGetCount` is that it provides an alternative to mocking the Apollo client Provider in the `LessonCard` stories
- The only other component that uses a GraphQL query is `AppNav` and its story is basically commented out due to a similar issue
- There may be more components that follow this pattern in the future

## Conclusion

- I appreciate the effectiveness and simplicity of using a prop (`shouldNotGetCount`) in place of more expensive/difficult Provider mock solution for Storybook. But it does make the code base more difficult to read/understand.
- We should decide on a method for mocking the Apollo client Provider if we want to view components in Storybook which rely on GraphQL queries
- Until we make a decision about how the Apollo client Provider should be mocked for component stories, I recommend that we follow the pattern established by `AppNav`: comment out the story
- [Issue #275](https://github.com/garageScript/c0d3-app/issues/275) was created to address/track this recommendation

## Discovery Process

### Remove Props

Remove unused `shouldNotGetCount` prop from `LessonCard`, `ReviewButton`, and `ReviewCount` components, and related Type and Story files.

```git
diff --git a/@types/lessonCard.d.ts b/@types/lessonCard.d.ts
index 814a7ef..947ba64 100644
--- a/@types/lessonCard.d.ts
+++ b/@types/lessonCard.d.ts
@@ -8,17 +8,14 @@ export type Props = {
   reviewUrl: string
   challengesUrl: string
   docUrl: string
-  shouldNotGetCount?: boolean
 }

 export type ReviewButtonProps = {
   isCompleted: boolean
   reviewUrl: string
   lessonId: number
-  shouldNotGetCount?: boolean
 }

 export type ReviewCountProps = {
-  shouldNotGetCount?: boolean
   lessonId: number
 }
diff --git a/components/LessonCard.tsx b/components/LessonCard.tsx
index 7d7ab51..0f0ee45 100644
--- a/components/LessonCard.tsx
+++ b/components/LessonCard.tsx
@@ -11,10 +11,6 @@ import NavLink from './NavLink'
 import '../scss/lessonCard.scss'

 const ReviewCount: React.FC<ReviewCountProps> = props => {
-  if (props.shouldNotGetCount) {
-    return null
-  }
-
   const { loading, data } = useQuery(GET_SUBMISSIONS, {
     variables: { lessonId: `${props.lessonId}` }
   })
@@ -26,7 +22,7 @@ const ReviewCount: React.FC<ReviewCountProps> = props => {
   }

   if (!data) {
-    return null
+    return <span> </span>
   }
   const pendingSubmissionsCount = data.submissions.reduce(
     (acc: number, val: any) => {
@@ -52,10 +48,7 @@ const ReviewButton: React.FC<ReviewButtonProps> = props => {
       className="btn btn-sm bg-primary text-white float-right mb-2 mr-2"
     >
       Review
-      <ReviewCount
-        shouldNotGetCount={props.shouldNotGetCount}
-        lessonId={props.lessonId}
-      />
+      <ReviewCount lessonId={props.lessonId} />
       Submissions
     </a>
   )
@@ -108,7 +101,6 @@ const LessonCard: React.FC<Props> = props => {
           <ReviewButton
             isCompleted={props.currentState === 'completed'}
             reviewUrl={props.reviewUrl}
-            shouldNotGetCount={props.shouldNotGetCount}
             lessonId={props.lessonId}
           />
         </div>
diff --git a/stories/components/LessonCard.stories.tsx b/stories/components/LessonCard.stories.tsx
index eefb9be..ee89806 100644
--- a/stories/components/LessonCard.stories.tsx
+++ b/stories/components/LessonCard.stories.tsx
@@ -41,7 +41,6 @@ export const withCompleted: React.FC = () => (
     challengeCount={7}
     description={`Create basic Front-End Mini-Projects that demonstrate User Interface logic and understanding of Web Development.`}
     currentState="completed"
-    shouldNotGetCount={true}
     reviewUrl="https://c0d3.com/teacher/5"
     challengesUrl="https://c0d3.com/student/24"
     docUrl="https://www.notion.so/JS-4-Front-End-Engineering-c59fbdd58dcc4214956f7856e0892b52"
```

### Test Fails

Testing results in two failures

- `LessonCard` snapshot fails because `ReviewButton` now renders differently. This is expected and will be addressed by updating the snapshot with `jest`.
- `InvariantError` error

  > Invariant Violation: Could not find "client" in the context or passed in as an option. Wrap the root component in an <ApolloProvider>, or pass an ApolloClient instance in via options.

  - I do not understand why removing what appears to have been an unused prop would cause issues with context

```x
yarn test
yarn run v1.22.4
$ jest --coverage
 PASS  helpers/mattermost.test.js
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/lodash/lodash.js as it exceeds the max of 500KB.
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/lodash/lodash.js as it exceeds the max of 500KB.
 PASS  helpers/mail.test.js
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/react-dom/cjs/react-dom.development.js as it exceeds the max of 500KB.
 PASS  helpers/logger.test.js (5.359s)
 PASS  components/ChallengeMaterial.test.js (11.507s)
 PASS  __tests__/pages/[lesson].test.js (12.504s)
 FAIL  components/LessonCard.test.js
  ● Lesson Card Complete State › Should render lessonCard with null if no data

    expect(received).toMatchSnapshot()

    Snapshot name: `Lesson Card Complete State Should render lessonCard with null if no data 1`

    - Snapshot  - 0
    + Received  + 3

    @@ -70,10 +70,13 @@
              </div>
              <a
                class="btn btn-sm bg-primary text-white float-right mb-2 mr-2"
              >
                Review
    +           <span>
    +
    +           </span>
                Submissions
              </a>
            </div>
          </div>
        </div>

      12 |
      13 |     const { container } = render(<LessonCard currentState="completed" />)
    > 14 |     expect(container).toMatchSnapshot()
         |                       ^
      15 |   })
      16 |   test('Should render lessonCard with loading...', async () => {
      17 |     useQuery.mockReturnValue({

      at Object.<anonymous> (components/LessonCard.test.js:14:23)

 › 1 snapshot failed.
 PASS  __tests__/pages/curriculum.test.js
 PASS  __tests__/pages/signup.test.js (9.098s)
 PASS  __tests__/pages/confirm/reset.test.js
 PASS  __tests__/pages/login.test.js
 PASS  components/AppNav.test.js
 PASS  __tests__/pages/forgotpassword.test.js
 PASS  helpers/controllers/alertController.test.js
 PASS  components/Layout.test.js
 PASS  components/AlertsDisplay.test.js
 PASS  containers/withQueryLoader.test.js
 PASS  __tests__/pages/index.test.js
 PASS  helpers/updateSubmission.test.js
 PASS  components/NavLink.test.js
 PASS  helpers/encoding.test.js
 PASS  __tests__/story.test.js (5.736s)
 PASS  helpers/useSession.test.js
 PASS  components/Button.test.js
 PASS  __tests__/pages/contributors.test.js
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/busboy/deps/encoding/encoding-indexes.js as it exceeds the max of 500KB.
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/busboy/deps/encoding/encoding-indexes.js as it exceeds the max of 500KB.
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/busboy/deps/encoding/encoding-indexes.js as it exceeds the max of 500KB.
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/busboy/deps/encoding/encoding-indexes.js as it exceeds the max of 500KB.
 PASS  graphql/resolvers.test.js (51.571s)
 PASS  helpers/controllers/submissionController.test.js (47.542s)
 PASS  helpers/controllers/authController.test.js (51.809s)
 PASS  helpers/controllers/passwordController.test.js (51.933s)
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/busboy/deps/encoding/encoding-indexes.js as it exceeds the max of 500KB.
 PASS  __tests__/pages/api/graphql.test.js (39.648s)
[BABEL] Note: The code generator has deoptimised the styling of /Users/danielthalhuber/code/c0d3/c0d3-app/node_modules/react-test-renderer/cjs/react-test-renderer.development.js as it exceeds the max of 500KB.
 FAIL  __tests__/storyshots.test.js (35.164s)
  ● Console

    console.error
      The above error occurred in the <ReviewCount> component:
          in ReviewCount (created by ReviewButton)
          in a (created by ReviewButton)
          in ReviewButton (created by LessonCard)
          in div (created by LessonCard)
          in div (created by LessonCard)
          in div (created by LessonCard)
          in LessonCard

      Consider adding an error boundary to your tree to customize error handling behavior.
      Visit https://fb.me/react-error-boundaries to learn more about error boundaries.

      at logCapturedError (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1386:17)
      at logError (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1387:794)
      at update.callback (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1511:107)
      at callCallback (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:357:355)
      at commitUpdateQueue (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:358:207)
      at commitLifeCycles (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1414:374)
      at commitLayoutEffects (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1994:169)
      at HTMLUnknownElement.callCallback (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1333:102)

  ● Storyshots › Components/LessonCard › With Completed

    Invariant Violation: Could not find "client" in the context or passed in as an option. Wrap the root component in an <ApolloProvider>, or pass an ApolloClient instance in via options.

      12 |
      13 | const ReviewCount: React.FC<ReviewCountProps> = props => {
    > 14 |   const { loading, data } = useQuery(GET_SUBMISSIONS, {
         |                             ^
      15 |     variables: { lessonId: `${props.lessonId}` }
      16 |   })
      17 |

      at new InvariantError (node_modules/ts-invariant/lib/invariant.esm.js:22:20)
      at invariant (node_modules/ts-invariant/lib/invariant.esm.js:35:4)
      at QueryData.OperationData.refreshClient (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:110:115)
      at QueryData.execute (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:195:10)
      at node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:566:55
      at useDeepMemo (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:513:14)
      at useBaseQuery (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:565:16)
      at useQuery (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:587:10)
      at ReviewCount (components/LessonCard.tsx:14:29)
      at renderWithHooks (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:655:153)
      at mountIndeterminateComponent (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:901:885)
      at beginWork (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1117:101)
      at performUnitOfWork (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1862:301)
      at workLoopSync (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1858:45)
      at performSyncWorkOnRoot (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1809:223)
      at node_modules/react-test-renderer/cjs/react-test-renderer.development.js:186:179
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:656:16)
      at runWithPriority (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:180:1029)
      at flushSyncCallbackQueueImpl (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:186:75)
      at flushSyncCallbackQueue (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:185:339)
      at scheduleUpdateOnFiber (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1661:1)
      at updateContainer (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:2197:313)
      at create (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:2237:1403)
      at getRenderedTree (node_modules/@storybook/addon-storyshots/dist/frameworks/react/renderTree.js:32:14)
      at node_modules/@storybook/addon-storyshots/dist/test-bodies.js:27:18
      at Object.<anonymous> (node_modules/@storybook/addon-storyshots/dist/api/snapshotsTestsTemplate.js:63:14)

------------------------------|---------|----------|---------|---------|-------------------
File                          | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
------------------------------|---------|----------|---------|---------|-------------------
All files                     |     100 |      100 |     100 |     100 |
 c0d3-app                     |     100 |      100 |     100 |     100 |
  contributors.js             |     100 |      100 |     100 |     100 |
 c0d3-app/.storybook          |     100 |      100 |     100 |     100 |
  main.js                     |     100 |      100 |     100 |     100 |
 c0d3-app/components          |     100 |      100 |     100 |     100 |
  AdditionalResources.tsx     |     100 |      100 |     100 |     100 |
  Alert.tsx                   |     100 |      100 |     100 |     100 |
  AlertsDisplay.tsx           |     100 |      100 |     100 |     100 |
  AnnouncementCard.tsx        |     100 |      100 |     100 |     100 |
  AppNav.tsx                  |     100 |      100 |     100 |     100 |
  Button.tsx                  |     100 |      100 |     100 |     100 |
  Card.tsx                    |     100 |      100 |     100 |     100 |
  ChallengeMaterial.tsx       |     100 |      100 |     100 |     100 |
  ContributorCard.tsx         |     100 |      100 |     100 |     100 |
  Footer.tsx                  |     100 |      100 |     100 |     100 |
  Input.tsx                   |     100 |      100 |     100 |     100 |
  InputGroup.tsx              |     100 |      100 |     100 |     100 |
  LandingPage.tsx             |     100 |      100 |     100 |     100 |
  Layout.tsx                  |     100 |      100 |     100 |     100 |
  LessonCard.tsx              |     100 |      100 |     100 |     100 |
  LessonTitleCard.tsx         |     100 |      100 |     100 |     100 |
  LoadingSpinner.tsx          |     100 |      100 |     100 |     100 |
  NavLink.tsx                 |     100 |      100 |     100 |     100 |
  ProfileImageInfo.tsx        |     100 |      100 |     100 |     100 |
  ProfileLessons.tsx          |     100 |      100 |     100 |     100 |
  ProfileSubmissions.tsx      |     100 |      100 |     100 |     100 |
  ProgressCard.tsx            |     100 |      100 |     100 |     100 |
  SubmissionCard.tsx          |     100 |      100 |     100 |     100 |
  UserInfoImage.tsx           |     100 |      100 |     100 |     100 |
 c0d3-app/components/theme    |     100 |      100 |     100 |     100 |
  Text.tsx                    |     100 |      100 |     100 |     100 |
  colors.tsx                  |     100 |      100 |     100 |     100 |
  sizes.tsx                   |     100 |      100 |     100 |     100 |
 c0d3-app/containers          |     100 |      100 |     100 |     100 |
  withQueryLoader.tsx         |     100 |      100 |     100 |     100 |
 c0d3-app/graphql             |     100 |      100 |     100 |     100 |
  queries.ts                  |     100 |      100 |     100 |     100 |
  resolvers.ts                |     100 |      100 |     100 |     100 |
  typeDefs.ts                 |       0 |        0 |       0 |       0 |
 c0d3-app/helpers             |     100 |      100 |     100 |     100 |
  dbload.ts                   |     100 |      100 |     100 |     100 |
  encoding.ts                 |     100 |      100 |     100 |     100 |
  findUser.ts                 |     100 |      100 |     100 |     100 |
  formValidation.tsx          |     100 |      100 |     100 |     100 |
  logger.ts                   |     100 |      100 |     100 |     100 |
  mail.ts                     |     100 |      100 |     100 |     100 |
  mattermost.ts               |     100 |      100 |     100 |     100 |
  updateSubmission.ts         |     100 |      100 |     100 |     100 |
  useSession.tsx              |     100 |      100 |     100 |     100 |
 c0d3-app/helpers/contexts    |     100 |      100 |     100 |     100 |
  session.ts                  |     100 |      100 |     100 |     100 |
 c0d3-app/helpers/controllers |     100 |      100 |     100 |     100 |
  alertController.ts          |     100 |      100 |     100 |     100 |
  authController.ts           |     100 |      100 |     100 |     100 |
  passwordController.ts       |     100 |      100 |     100 |     100 |
  submissionController.ts     |     100 |      100 |     100 |     100 |
 c0d3-app/helpers/models      |     100 |      100 |     100 |     100 |
  Alert.ts                    |     100 |      100 |     100 |     100 |
  Challenge.ts                |     100 |      100 |     100 |     100 |
  Lesson.ts                   |     100 |      100 |     100 |     100 |
  Submission.ts               |     100 |      100 |     100 |     100 |
  User.ts                     |     100 |      100 |     100 |     100 |
  UserLesson.ts               |     100 |      100 |     100 |     100 |
 c0d3-app/pages               |     100 |      100 |     100 |     100 |
  contributors.tsx            |     100 |      100 |     100 |     100 |
  curriculum.tsx              |     100 |      100 |     100 |     100 |
  forgotpassword.tsx          |     100 |      100 |     100 |     100 |
  index.tsx                   |     100 |      100 |     100 |     100 |
  login.tsx                   |     100 |      100 |     100 |     100 |
  signup.tsx                  |     100 |      100 |     100 |     100 |
 c0d3-app/pages/api           |     100 |      100 |     100 |     100 |
  graphql.ts                  |     100 |      100 |     100 |     100 |
 c0d3-app/pages/confirm       |     100 |      100 |     100 |     100 |
  [token].tsx                 |     100 |      100 |     100 |     100 |
 c0d3-app/pages/curriculum    |     100 |      100 |     100 |     100 |
  [lesson].tsx                |     100 |      100 |     100 |     100 |
------------------------------|---------|----------|---------|---------|-------------------
Summary of all failing tests
 FAIL  components/LessonCard.test.js
  ● Lesson Card Complete State › Should render lessonCard with null if no data

    expect(received).toMatchSnapshot()

    Snapshot name: `Lesson Card Complete State Should render lessonCard with null if no data 1`

    - Snapshot  - 0
    + Received  + 3

    @@ -70,10 +70,13 @@
              </div>
              <a
                class="btn btn-sm bg-primary text-white float-right mb-2 mr-2"
              >
                Review
    +           <span>
    +
    +           </span>
                Submissions
              </a>
            </div>
          </div>
        </div>

      12 |
      13 |     const { container } = render(<LessonCard currentState="completed" />)
    > 14 |     expect(container).toMatchSnapshot()
         |                       ^
      15 |   })
      16 |   test('Should render lessonCard with loading...', async () => {
      17 |     useQuery.mockReturnValue({

      at Object.<anonymous> (components/LessonCard.test.js:14:23)

 FAIL  __tests__/storyshots.test.js (35.164s)
  ● Storyshots › Components/LessonCard › With Completed

    Invariant Violation: Could not find "client" in the context or passed in as an option. Wrap the root component in an <ApolloProvider>, or pass an ApolloClient instance in via options.

      12 |
      13 | const ReviewCount: React.FC<ReviewCountProps> = props => {
    > 14 |   const { loading, data } = useQuery(GET_SUBMISSIONS, {
         |                             ^
      15 |     variables: { lessonId: `${props.lessonId}` }
      16 |   })
      17 |

      at new InvariantError (node_modules/ts-invariant/lib/invariant.esm.js:22:20)
      at invariant (node_modules/ts-invariant/lib/invariant.esm.js:35:4)
      at QueryData.OperationData.refreshClient (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:110:115)
      at QueryData.execute (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:195:10)
      at node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:566:55
      at useDeepMemo (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:513:14)
      at useBaseQuery (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:565:16)
      at useQuery (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:587:10)
      at ReviewCount (components/LessonCard.tsx:14:29)
      at renderWithHooks (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:655:153)
      at mountIndeterminateComponent (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:901:885)
      at beginWork (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1117:101)
      at performUnitOfWork (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1862:301)
      at workLoopSync (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1858:45)
      at performSyncWorkOnRoot (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1809:223)
      at node_modules/react-test-renderer/cjs/react-test-renderer.development.js:186:179
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:656:16)
      at runWithPriority (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:180:1029)
      at flushSyncCallbackQueueImpl (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:186:75)
      at flushSyncCallbackQueue (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:185:339)
      at scheduleUpdateOnFiber (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1661:1)
      at updateContainer (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:2197:313)
      at create (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:2237:1403)
      at getRenderedTree (node_modules/@storybook/addon-storyshots/dist/frameworks/react/renderTree.js:32:14)
      at node_modules/@storybook/addon-storyshots/dist/test-bodies.js:27:18
      at Object.<anonymous> (node_modules/@storybook/addon-storyshots/dist/api/snapshotsTestsTemplate.js:63:14)


Snapshot Summary
 › 1 snapshot failed from 1 test suite. Inspect your code changes or run `yarn test -u` to update them.

Test Suites: 2 failed, 28 passed, 30 total
Tests:       2 failed, 217 passed, 219 total
Snapshots:   1 failed, 104 passed, 105 total
Time:        65.32s
Ran all test suites.
error Command failed with exit code 1.
```

### Storybook Also Fails

Run `start-storybook -p $STORY_PORT -c .storybook -s ./public`, and then observe InvariantError in UI for `LessonCard` `withCompleted`.

```x
InvariantError@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:136371:28
invariant@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:136383:15
./node_modules/@apollo/react-hooks/lib/react-hooks.esm.js/OperationData.prototype.refreshClient@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:199:92
./node_modules/@apollo/react-hooks/lib/react-hooks.esm.js/QueryData.prototype.execute@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:262:14
useBaseQuery/result<@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:548:95
useDeepMemo@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:514:42
useBaseQuery@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:548:29
useQuery@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:568:12
ReviewCount@http://localhost:6006/main.b402bd9341357df0ae13.bundle.js:2441:87
renderWithHooks@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:100735:27
mountIndeterminateComponent@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:103414:13
beginWork@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:104528:16
callCallback@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:86120:14
invokeGuardedCallbackDev@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:86169:16
invokeGuardedCallback@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:86224:31
beginWork$1@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:109135:28
performUnitOfWork@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:108086:12
workLoopSync@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:108062:22
performSyncWorkOnRoot@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:107688:9
scheduleUpdateOnFiber@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:107120:28
updateContainer@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:110305:15
legacyRenderSubtreeIntoContainer/<@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:110690:22
unbatchedUpdates@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:107835:12
legacyRenderSubtreeIntoContainer@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:110689:21
render@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:110772:10
render/<@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:8125:26
render@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:8124:10
_callee$@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:8216:20
tryCatch@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:131615:40
invoke@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:131844:30
defineIteratorMethods/</prototype[method]@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:131667:21
asyncGeneratorStep@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:8099:103
_next@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:8101:212
_asyncToGenerator/</<@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:8101:369
_asyncToGenerator/<@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:8101:97
renderMain@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:8189:22
_callee$@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:7289:30
tryCatch@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:131615:40
invoke@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:131844:30
defineIteratorMethods/</prototype[method]@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:131667:21
asyncGeneratorStep@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:7003:103
_next@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:7005:212
_asyncToGenerator/</<@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:7005:369
_asyncToGenerator/<@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:7005:97
renderMain@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:7308:16
renderUI@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:7335:19
emit@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:37338:35
setSelection/<@http://localhost:6006/vendors~main.b402bd9341357df0ae13.bundle.js:6184:16
```

### Update Snapshot and Test Still Fails

After updating the `LessonCard` snapshot, only the `InvariantError` error remains.

```x
./node_modules/.bin/jest --updateSnapshot
 PASS  components/LessonCard.test.js
 › 1 snapshot updated.
 PASS  __tests__/pages/api/graphql.test.js (5.826s)
 PASS  __tests__/pages/[lesson].test.js
 PASS  graphql/resolvers.test.js (5.069s)
 PASS  helpers/controllers/submissionController.test.js (5.183s)
 PASS  helpers/controllers/passwordController.test.js (5.475s)
 PASS  helpers/controllers/authController.test.js (5.475s)
 PASS  helpers/mail.test.js
 PASS  helpers/logger.test.js
 PASS  helpers/mattermost.test.js
 PASS  helpers/updateSubmission.test.js
 PASS  __tests__/story.test.js
 PASS  __tests__/pages/signup.test.js
 PASS  helpers/controllers/alertController.test.js
 PASS  __tests__/pages/curriculum.test.js
 PASS  helpers/useSession.test.js
 PASS  __tests__/pages/login.test.js
 PASS  components/AlertsDisplay.test.js
 PASS  components/ChallengeMaterial.test.js
 PASS  __tests__/pages/index.test.js
 PASS  __tests__/pages/confirm/reset.test.js
 PASS  components/Button.test.js
 PASS  components/NavLink.test.js
 PASS  components/Layout.test.js
 PASS  containers/withQueryLoader.test.js
 PASS  __tests__/pages/forgotpassword.test.js
 PASS  helpers/encoding.test.js
 PASS  __tests__/pages/contributors.test.js
 PASS  components/AppNav.test.js
 FAIL  __tests__/storyshots.test.js (9.579s)
  ● Console

    console.error
      The above error occurred in the <ReviewCount> component:
          in ReviewCount (created by ReviewButton)
          in a (created by ReviewButton)
          in ReviewButton (created by LessonCard)
          in div (created by LessonCard)
          in div (created by LessonCard)
          in div (created by LessonCard)
          in LessonCard

      Consider adding an error boundary to your tree to customize error handling behavior.
      Visit https://fb.me/react-error-boundaries to learn more about error boundaries.

      at logCapturedError (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:10141:21)
      at logError (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:10178:5)
      at update.callback (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:11288:5)
      at callCallback (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:3259:12)
      at commitUpdateQueue (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:3280:9)
      at commitLifeCycles (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:10497:11)
      at commitLayoutEffects (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:13295:7)
      at HTMLUnknownElement.callCallback (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:9972:14)

  ● Storyshots › Components/LessonCard › With Completed

    Invariant Violation: Could not find "client" in the context or passed in as an option. Wrap the root component in an <ApolloProvider>, or pass an ApolloClient instance in via options.

      12 |
      13 | const ReviewCount: React.FC<ReviewCountProps> = props => {
    > 14 |   const { loading, data } = useQuery(GET_SUBMISSIONS, {
         |                             ^
      15 |     variables: { lessonId: `${props.lessonId}` }
      16 |   })
      17 |

      at new InvariantError (node_modules/ts-invariant/lib/invariant.esm.js:12:28)
      at invariant (node_modules/ts-invariant/lib/invariant.esm.js:24:15)
      at QueryData.OperationData.refreshClient (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:62:115)
      at QueryData.execute (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:147:10)
      at node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:518:55
      at useDeepMemo (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:465:14)
      at useBaseQuery (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:517:16)
      at useQuery (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:539:10)
      at ReviewCount (components/LessonCard.tsx:14:29)
      at renderWithHooks (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:5552:18)
      at mountIndeterminateComponent (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:7918:13)
      at beginWork (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:9019:16)
      at performUnitOfWork (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:12649:12)
      at workLoopSync (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:12622:22)
      at performSyncWorkOnRoot (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:12333:9)
      at node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1825:24
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:653:12)
      at runWithPriority (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1775:10)
      at flushSyncCallbackQueueImpl (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1820:7)
      at flushSyncCallbackQueue (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1808:3)
      at scheduleUpdateOnFiber (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:11776:9)
      at updateContainer (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:14747:3)
      at create (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:15455:5)
      at getRenderedTree (node_modules/@storybook/addon-storyshots/dist/frameworks/react/renderTree.js:23:16)
      at node_modules/@storybook/addon-storyshots/dist/test-bodies.js:10:22
      at Object.<anonymous> (node_modules/@storybook/addon-storyshots/dist/api/snapshotsTestsTemplate.js:42:20)

Summary of all failing tests
 FAIL  __tests__/storyshots.test.js (9.579s)
  ● Storyshots › Components/LessonCard › With Completed

    Invariant Violation: Could not find "client" in the context or passed in as an option. Wrap the root component in an <ApolloProvider>, or pass an ApolloClient instance in via options.

      12 |
      13 | const ReviewCount: React.FC<ReviewCountProps> = props => {
    > 14 |   const { loading, data } = useQuery(GET_SUBMISSIONS, {
         |                             ^
      15 |     variables: { lessonId: `${props.lessonId}` }
      16 |   })
      17 |

      at new InvariantError (node_modules/ts-invariant/lib/invariant.esm.js:12:28)
      at invariant (node_modules/ts-invariant/lib/invariant.esm.js:24:15)
      at QueryData.OperationData.refreshClient (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:62:115)
      at QueryData.execute (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:147:10)
      at node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:518:55
      at useDeepMemo (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:465:14)
      at useBaseQuery (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:517:16)
      at useQuery (node_modules/@apollo/react-hooks/lib/react-hooks.cjs.js:539:10)
      at ReviewCount (components/LessonCard.tsx:14:29)
      at renderWithHooks (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:5552:18)
      at mountIndeterminateComponent (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:7918:13)
      at beginWork (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:9019:16)
      at performUnitOfWork (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:12649:12)
      at workLoopSync (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:12622:22)
      at performSyncWorkOnRoot (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:12333:9)
      at node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1825:24
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:653:12)
      at runWithPriority (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1775:10)
      at flushSyncCallbackQueueImpl (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1820:7)
      at flushSyncCallbackQueue (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:1808:3)
      at scheduleUpdateOnFiber (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:11776:9)
      at updateContainer (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:14747:3)
      at create (node_modules/react-test-renderer/cjs/react-test-renderer.development.js:15455:5)
      at getRenderedTree (node_modules/@storybook/addon-storyshots/dist/frameworks/react/renderTree.js:23:16)
      at node_modules/@storybook/addon-storyshots/dist/test-bodies.js:10:22
      at Object.<anonymous> (node_modules/@storybook/addon-storyshots/dist/api/snapshotsTestsTemplate.js:42:20)


Snapshot Summary
 › 1 snapshot updated from 1 test suite.

Test Suites: 1 failed, 29 passed, 30 total
Tests:       1 failed, 218 passed, 219 total
Snapshots:   1 updated, 104 passed, 105 total
Time:        11.154s, estimated 52s
Ran all test suites.
```
