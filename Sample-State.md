```js
{
entities: {
  users: {
    1: {
      id: 1,
      username: 'RillowAlex',
      email: 'alex@rillow.org',
      },
    2: {
      id: 2,
      username: 'RillowSpencer',
      email: 'spencer@rillow.org',
      }
  },
  listings: {
    1: {
      id: 1,
      creator: 1,
      purchase: true,
      price: 500000,
      num_bedrooms: 2,
      num_bathrooms: 2.0,
      street_number: 825,
      street_name: 'Battery St.',
      city: 'San Francisco',
      state: 'California',
      zipcode: 94111
    },
    2: {
      id: 2,
      creator: 1,
      purchase: false,
      price: 5000,
      num_bedrooms: 6,
      num_bathrooms: 5.5,
      street_number: 90,
      street_name: '5th Avenue',
      city: 'New York',
      state: 'New York',
      zipcode: 10011
    }
  },
  fav_list: {
    1: {
      id: 1,
      listing_id: 2,
      favoriter_id: 2
    }
  },
  tours: {
    1: {
        id: 1,
        tourist_id: 2,
        agent_id: 1,
        tour_time: December 15, 2021, 08:00:00
    }
  }
}
}
```