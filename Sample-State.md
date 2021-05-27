``` Javascript
 {
    entities: {

      users: {
        1: {
          id: 1,
          name: "Alejandro",
          email: "alex1@gmail.com"
        },
        2: {
          id: 2,
          name: "David",
          email: "jdavid@yahoo.com"
        },
        3: {
          id: 3,
          name: "Sapnap",
          email: "sapnap@outlook.com"
        }
      },

      stores: {
        31: {
          id: 31,
          name: "Hobby2000",
          description: "Your one place to buy anything for your hobby.",
          numSales: 0,
          ownerId: 3
        }       
      },

      products: {
        22: {
          id: 11,
          name: "Crystal Case",
          description: "A beautiful crystal case to display your collectibles.",
          price: "19.99",
          storeId: 31,
        },
        34: {
          id: 34,
          name: "144 LED Strips",
          description: "Great quality LED strip with 144 led per feet, perfect for some custom decoration.",
          price: "29.99",
          storeId: 31,
        }
      },

      carts: {
        1: {
          id: 1,
          userID: 1
        },
        3: {
          id: 3,
          userID: 2,
        }
      },

      cartItems: {
        1: {
          id: 1,
          cartID: 1,
          productID: 11
        },
        2: {
          id: 2,
          cartID: 1,
          productID: 11
        },
        3: {
          id: 3,
          cartID: 3,
          productID: 34
        }
      },
      
      reviews: {
        1: {
          id: 1,
          rating: 5,
          body: "Great case beautiful and easy to set."
          userId: 2,
          productId: 11,
        },
        2: {
          id: 2,
          rating: 3,
          body: "Lights are great only issue is the glue in the back is very easy to peel off."
          userId: 2,
          productId: 34,
        }
      },

    ui: {},

    errors: {},
      
    session: {
      currentUser: {
        id: 1
      }
    }
  }    