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
        open_at: ,
        closes_at: ,
        days_open:
      }
    },
    reservations: {
      1: {
        id: 1, 
        time: ,
        user_id: 1, 
        party_size: 2,
        occasion: , 
        requests: ,
        restaurant_id: 1,
      }
    },
    users: {
      1: {
        id: 1,
        email: 'someguy@gmail.com',
        first_name: 'john',
        last_name: 'smith',
        phone_number: '1234567890',
        display_name: 'someguy'
      }
    },
    ratings: {
      1: {
        id: 1,
        overall: 4,
        food: 4,
        ambiance: 4,
        review: '...',
        author_id: 1,
        restaurant_id: 1
      }
    }
  },
  ui: {
    modal: false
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