```js
{
  entities:{
    users:{
            1:{
                id: 1,
                name: "Vincent Shan",
                email: "vincent@gmail.com"
              },
            2:{
                id: 2 ,
                name: "Amin Babar",
                email: "amin@gmail.com"
              },
            3:{
                id: 3,
                name: "Clarence Smith",
                email: "clarence@gmail.com"
              }
          },
    products:{
                1:{
                  id: 1,
                  name: "Street Fighter 6",
                  description: "Capcom's brand new fighting game",
                  category: "game",
                  price: 69.99
                },
                2:{
                  id: 2,
                  name: "Starbucks ground coffee",
                  description: "lots of caffeine",
                  category: "beverage",
                  price: 18.99
                },
                3:{
                  id: 3,
                  name: "blazblue t-shirt",
                  description: "medium sized t-shirt, of Jin Kisaragi",
                  category: "clothing",
                  price: 49.99
                }
            },
    reviews:{
                1: {
                  id: 1,
                  userId: 1,
                  productId: 1,
                  body: "I am loving the system mechanics of the new game",
                  rating: 5
                },
                2: {
                  id: 2,
                  userId: 2,
                  productId: 2,
                  body: "Starbucks coffee hits the spot in the morning",
                  rating: 5
                },
                3: {
                  id: 3,
                  userId: 3,
                  productId: 3,
                  body: "I love this anime t-shirt",
                  rating: 5
                }
            },
    cartItems:{
                1: {
                  id: 1,
                  userId: 1,
                  productId: 1,
                  quantity: 1
                },
                2: {
                  id: 2,
                  userId: 2,
                  productId: 2,
                  quantity: 3
                }
             }
          },
   orders:{
                1: {
                  id: 1,
                  userId: 1,
                  cartItemId: 1,
                },
                2: {
                  id: 2,
                  userId: 2,
                  cartItemId: 2,
                }
             }
  },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect email/password combination"],
      reviewForm: ["review must not be blank"],
    },
    session: { currentUserId: 1 }
}


```