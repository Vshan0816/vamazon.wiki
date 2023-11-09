```js
{
  entities:{
    users:{
            1:{
                id: 1,
                username: "Vincent Shan",
                email: "vincent@gmail.com"
              },
            2:{
                id: 2                id: 2

                username: "Amin Babar",
                email: "amin@gmail.com"
              },
            3:{
                id: 3,
                username: "Clarence Smith",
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
                  user_id: 1,
                  product_id: 1,
                  body: "I am loving the system mechanics of the new game",
                  rating: 5
                },
                2: {
                  id: 2,
                  user_id: 2,
                  product_id: 2,
                  body: "Starbucks coffee hits the spot in the morning",
                  rating: 5
                },
                3: {
                  id: 3,
                  user_id: 3,
                  product_id: 3,
                  body: "I love this anime t-shirt",
                  rating: 5
                }
            },
    cart_items:{
                1: {
                  id: 1,
                  user_id: 1,
                  product_id: 1,
                  quantity: 1
                },
                2: {
                  id: 2,
                  user_id: 2,
                  product_id: 2,
                  quantity: 3
                }
             }
          },
   orders:{
                1: {
                  id: 1,
                  user_id: 1,
                  cart_item_id: 1,
                },
                2: {
                  id: 2,
                  user_id: 2,
                  cart_item_id: 2,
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