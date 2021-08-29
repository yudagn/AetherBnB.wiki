```js
{
  entities: {
      users: {
          6: {
              id: 6,
              email: 'alex845@gmail.com',
              first_name: 'Alex',
              last_name: 'Shaw',
              bio: 'I love visting new places!'
          }
      },

    listings: {
          27: {
              id: 27,
              title: 'Lovely home on the river'
              host_id: 6,
              address: '438 Fordon Place',
              state: 'New York',
              city: 'Poughkeepsie',
              zip_code: 12601,
              num_beds: 6,
              latitude: 41.722557,
              longitude: -73.948838,
              price: 100
          }
    },

    bookings: {
          873: {
              id: 873,
              start_date: '2022-08-19',
              end_date: '2022-8-25',
              num_guests: 3,
              guest_id: 6,
              listing_id: 32
          },

          924: {
            id: 924,
            start_date: '2020-10-05',
            end_date: '2020-10-11',
            num_guests: 5,
            guest_id: 6,
            listing_id: 84
        }
    },

    reviews: {
          id: 736,
          body: 'I had a wonderful time, the host was wonderful to work with!',
          rating: 4.833,
          guest_id: 6,
          listing_id: 924,
          cleanliness: 5,
          communication: 5,
          check_in: 5,
          accuracy: 5,
          location: 4,
          value: 5
    }

  },

  ui: {
      modal: 'login'
  },

  errors: {
      login: ['Invalid credentials'],
  },

  session: {
      currentUserId: 6,
      currentUserBookings: [873, 924]
  }


}


```