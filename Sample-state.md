```js
{
  Entities: {
    Reviews: {
      1: {
        id: 1,
        rating: 5,
        body: "Beautiful Paint",
        userId: 1,
      },
      2: {
        id: 2,
        rating: 4,
        body: "Amazing Lamps",
        userId: 2,
      },
      3: {
        id: 3,
        rating: 3,
        body: "Great T-shirts, but do not last",
        userId: 3,
      },
    },
  },
  users: {
      1: {
        id: 1,
        email: "person1@gmail.com",       
      },
      2: {
        id: 2,
        email: "person2@gmail.com",
      },
      3: {
        id: 3,
        email: "person2@gmail.com",
      },
    },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    ShoppingCart: ["Cannot complete purchase without login"],
    ReviewsForm: ["Review body cannot be blank"],
    Rating: ["Have to choose between 1-5"],
  },
  session: { currentUserId: 1 }
}