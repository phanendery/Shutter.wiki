```js
{
  entities: {
    pics: {
      1: {
        id: 1,
        img_name,
        img_file,
        authorId: 11,
      },
      2: {
        id: 2,
        img_name,
        img_file,
        authorId: 25,
      },
      3: {
        id: 3,
        img_name,
        img_file,
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "picasso",
        authoredPicId: [1, 3],        
      },
      25: {
        id: 25,
        username: "mikal",
        authoredPicID: [2],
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