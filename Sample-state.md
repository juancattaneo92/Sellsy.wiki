```js
{
  Products: {
    Reviews: {
      1: {
        id: 1,
        body: "Beautiful Paint",
        userId: 1,
      },
      2: {
        id: 2,
        body: "Amazing Lamps",
        userId: 2,
      },
      3: {
        id: 3,
        body: "Perfect T-shirts",
        userId: 3,
      }
    },
    users: {
      1: {
        id: 1,
        email: "person1@gmail.com",       
      },
      2: {
        id: 2,
        email: "person2@gmail.com",

       2: {
        id: 2,
        email: "person2@gmail.com",
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}