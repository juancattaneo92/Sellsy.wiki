```js
{
  Entities: {
    reviews: {
      1: {
        id: 1,
        rating: 5,
        body: "Beautiful Paint",
        productId: 1,
        userId: 1,
      },
      2: {
        id: 2,
        rating: 4,
        body: "Amazing Lamps",
        productId: 2,
        userId: 2,
      },
      3: {
        id: 3,
        rating: 3,
        body: "Great T-shirts, but do not last",
        productId: 3,
        userId: 3,
      },
    },
   products: {
      1: {
        id: 1,
        title: "Paint",
        description: "Paints hand-made, with natural oils",
        price: 50.00,
        shoppingCartId: 1,
        ,       
      },
      2: {
        id: 2,
        title: "Lamps",
        description: "Hand-made lamps with recycled materials",
        price: 40.00,
        shoppingCartId: 2,
        ,
      },
      3: {
        id: 3,
        title: "T-shirts",
        description: "Printed t-shirts with anything you would like",
        price: 20.00,
        shoppingCartId: 3,
        ,
      },
    },
    users: {
      1: {
        id: 1,
        email: "mary67@gmail.com",       
      },
      2: {
        id: 2,
        email: "kevin_45@gmail.com",
      },
      3: {
        id: 3,
        email: "natalie.eilatan@gmail.com",
      },
    },
     shopping_cart: {
      1: {
        id: 1,
        userId: 1,
        productId: 1,
        quantity: 1,       
      },
      2: {
        id: 2,
        userId: 2,
        productId: 2,
        quantity: 2, 
      },
      3: {
        id: 3,
        userId: 3,
        productId: 3,
        quantity: 3, 
      },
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