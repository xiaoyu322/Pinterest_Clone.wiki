```
{
  entities: {
    pins: {
      1: {
        id: 1,
        authorId: 11,
        boardId: 1,
      },
      2: {
        id: 2,
        authorId: 12,
        boardId: 12,
      },
    },
    users: {
      11: {
        id: 11,
        username: "orca",
        email: "orca111@mail.com"
      },
      12: {
        id: 12,
        username: "whale",
        email: "whale222@mail.com"
      },
    },
    boards: {
      1: {
        id: 1,
        authorId: 11, 
      },
      12: {
        id: 12,
        authorId: 12, 
      },
    },
    tags: {
      1: {
        id: 1,
        tag_name: "haircut", 
      },
      2: {
        id: 2,
        tag_name: "makeup", 
      },
    },
  },
  errors: {
    login: ["Incorrect username/password combination"],
    tagsForm: ["tag body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```