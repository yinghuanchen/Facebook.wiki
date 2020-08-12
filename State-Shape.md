```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Emily Chen", 
        email: "123@appacademy.io", 
        gender: "F",
        authoredPostIds: [1, 3],
        authoredCommentsIds: [2],
        likedPostIds: [2],       
      },
      2: {
        id: 2,
        username: "Mandy Chang",
        email: "mandy@gmail.com", 
        gender: "F",
        authoredPostIds: [2],
        authoredCommentsIds: [1],
        likedPostIds: [1,3], 
      }
    },
	posts: {
      1: {
        id: 1,
        body: "I got admission from App Academy!",
        authorId: 1,
        wallOwnerId: 1, 
        likerIds: [2],
      },
      2: {
        id: 2,
        body: "So hot!!!!",
        authorId: 2,
        wallOwnerId: 2, 
        likerIds: [1],
      },
      3: {
        id: 3,
        body: "Happy Birthday :)",
        authorId: 1,
        wallOwnerId: 2, 
        likerIds: [2],
      }
    }, 
    comments: {
        1: {
            id: 1,
            body: "Congrats!",
            postId: 1,
            authorId: 2,
        }, 
        2: {
            id: 2,
            body: "Thanks",
            postId: 1,
            authorId: 1,
        }, 
    }, 
  },
  errors: {
    signup: ["Password should be longer than 6 characters"],
    login: ["Incorrect username/password combination"], 
  },
  session: { currentUserId: 1 }
}
```