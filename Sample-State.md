* {
*   entities: {
*     comments: {
*       1: {
*         id: 1,
*         body: "Good Item! Loved the nautical theme.",
*         author_id: 13,
*         rating: 4.5,
*         item_id: 1,
*       },
*       2: {
*         id: 2,
*         body: "Bad. No.",
*         author_id: 2,
*         rating: 1,
*         item_id: 1,
*       }
*     }
*     users: {
*       13: {
*         id: 13,
*         username:"GoodPerson",
*         img-url:"cool_dude.jpeg"
*       }
*       2:{
*         id: 2,
*         username:"Party231",
*         img-url:"funnythings.jpeg"
*       }
*     }
*     items: {
*       1: {
*         id: 1,
*         shop_id: 4,
*         img_url:"pictureofaboat.jpeg",
*         description:"Boat for Boating",
*         title:"Solid gold boat!",
*       }
*     }
*     shop: {
*       4: {
*         id: 4,
*         shop_ownder_id: 67,
*         shop_name: "Get your solid gold boats here!",
*       }
*     }
*     shoppingCart: {
*       89: {
*         id: 89,
*         user_id: 2,
*         item_id: 44,
*         quantity: 72,
*       }
*     }
*   }
*   ui: {
*     loading: true/false
*   },
*   errors: {
*     login: ["Incorrect Login Credentials"],
*     reviewForm: ["Body cannot be blank", "Choose a rating"],
*   },
*   session: {
*     currentUser: {
*       id: 2,
*       username: "Party231",
*       img_url "funnythings.jpeg",
*     }
*   }
* }
