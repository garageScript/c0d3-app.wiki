# Data redemiation [bug](https://github.com/garageScript/c0d3-app/issues/222)

```javascript
const updatePassingLessonsForUsers = async () => {
  // All submissions within the last x days
  const timeAgo = 1000*60*60*24*7
  const submissionEntries = await Submission.findAll({
    where: {
      createdAt: {
        [Op.gt]: Date.now() - timeAgo
      }
    }
  })

  const submissions = submissionEntries.map(s => s.dataValues)
  console.log(`There has ${submissions.length} submissions since ${new Date(timeAgo)}`)

  // This builds a map of only passed submissions
  /* submissionMap Structure
  {
    lessonId: {
      userId: [challengeId, challengeId, etc]
    }
  }
  */
  const submissionMap = submissions.reduce((acc, s)=> {
    if (s.status !== 'passed') {
      return acc
    }
    const userMap = acc[s.lessonId] || {}
    const list = userMap[s.userId] || []
    list.push(s.challengeId)

    userMap[s.userId] = list
    acc[s.lessonId]  = userMap
    return acc
  }, {})

  const allRecords = [] // Keeps track of records processed

  // Goes through submissionMap - lessonId, all users
  //   Gets challengeIds for lessonId
  //   Goes through all users for that lesson
  //     If the user challengeIds matches lesson challengeIds, then users has completed lesson
  await Promise.all(Object.entries(submissionMap).map( async ([lessonId, userMap]) => {
    const challengeIds = await getChallengeIdStringsForLesson(lessonId)
    Object.entries(userMap).forEach( async ([userId, submissions]) => {
      const submissionStr = submissions.sort().join(',')
      console.log('comparing', submissionStr === challengeIds)
      if (submissionStr === challengeIds) {

        // Keep record
        allRecords.push({
          userId, lessonId
        })

        const userLesson = await UserLesson.findOrCreate({ where: {
          userId,
          lessonId,
        } })

        if (!userLesson[0].isPassed) {
          console.log('setting user lesson to isPassed', lessonId, userId)
          await userLesson[0].update({
            isPassed: Date.now()
          })
        }

      }
    })
  }))

  console.log(allRecords.length)
}
```