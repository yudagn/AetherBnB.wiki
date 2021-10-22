```js
{
  entities: {
      users: {
          1: {
              id: 1, 
              fname: 'Demo',
              lname: 'User',
              email: "demouser@gmail.com",
              bio: "I'm a demo user!",
              reviews: {
                        id: 736,
                        body: 'I had a wonderful time, the host was wonderful to work with!',
                        rating: 4.833,
                        guest_id: 1,
                        listing_id: 27,
                        cleanliness: 5,
                        communication: 5,
                        check_in: 5,
                        accuracy: 5,
                        location: 4,
                        value: 5
             }
           },

          6: {
              id: 6,
              fname: 'Alex',
              lname: 'Shaw',
              email: 'alex845@gmail.com',
              bio: 'I love visting new places!',
              reviews: {
                        id: 468,
                        body: 'It was alright',
                        rating: 4.833,
                        guest_id: 6,
                        listing_id: 6,
                        cleanliness: 5,
                        communication: 5,
                        check_in: 5,
                        accuracy: 5,
                        location: 4,
                        value: 5
             }
          }
      },

    listings: {
           6: {
              id: 6,
              title: "The Waste Land",
              host_id: 2,
              address: "161 Crist Ridge",
              state: "Alaska",
              city: "Vernview",
              zip_code: 58668,
              num_beds: 9,
              latitude: 62.5803720258815,
              longitude: 119.443205948438,
              price: 474,
              reviews: {
                        id: 468,
                        body: 'It was alright',
                        rating: 4.833,
                        guest_id: 6,
                        listing_id: 6,
                        cleanliness: 5,
                        communication: 5,
                        check_in: 5,
                        accuracy: 5,
                        location: 4,
                        value: 5
             }
           },

          27: {
              id: 27,
              title: 'Lovely home on the river',
              host_id: 6,
              address: '438 Fordon Place',
              state: 'New York',
              city: 'Poughkeepsie',
              zip_code: 12601,
              num_beds: 6,
              latitude: 41.722557,
              longitude: -73.948838,
              price: 100,
              reviews: {
                        id: 736,
                        body: 'I had a wonderful time, the host was wonderful to work with!',
                        rating: 4.833,
                        guest_id: 1,
                        listing_id: 27,
                        cleanliness: 5,
                        communication: 5,
                        check_in: 5,
                        accuracy: 5,
                        location: 4,
                        value: 5
             }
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

  },

  ui: {
      modal: 'login'
  },

  errors: {
      login: ['Invalid credentials'],
      review: ['Please fill out all fields']
  },

  session: {
      currentUserId: 6,
      currentUserBookings: [873, 924]
  }


}


```