```js
{
  entities: {
    pics: {
      1: {
        id: 1,
        imgName,
        imgFile,
        authorId: 11,
      },
      2: {
        id: 2,
        imgName,
        imgFile,
        authorId: 25,
      },
      3: {
        id: 3,
        imgName,
        imgFile,
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "picasso"       
      },
      25: {
        id: 25,
        username: "mikal"
      }
    },
    userFollows: {
      10: {
        followerId: 11,
        userId: 1,
      },
      11: {
        followerId: 25,
        userId: 1,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}