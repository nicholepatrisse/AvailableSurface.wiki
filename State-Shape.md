```javascript
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Perry's Union Street",
        address: "1944 Union Street",
        city: "San Francisco",
        state: "CA",
        lat: 37.797904,
        lng: -122.431332,
        price: 2,
        capacity: 100,
        description: "",
        openAt: ,
        closesAt: ,
        daysOpen:
      }
    },
    reservations: {
      1: {
        id: 1, 
        time: ,
        userId: 1, 
        partySize: 2,
        occasion: , 
        requests: ,
        restaurantId: 1,
      }
    },
    users: {
      1: {
        id: 1,
        email: 'someguy@gmail.com',
        firstName: 'john',
        lastName: 'smith',
        phoneNumber: '1234567890',
        displayName: 'someguy'
      }
    },
    ratings: {
      1: {
        id: 1,
        overall: 4,
        food: 4,
        ambiance: 4,
        review: '...',
        authorId: 1,
        restaurantId: 1
      }
    }
  },
  ui: {
    filters: {},
    modal: null
  },
  errors: {
    session: [],
  },
  session: {
    userId: 1,
    }
  }
}


```