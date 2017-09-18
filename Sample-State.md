    {
      entities: {
        users: {
          1: {
            id: 1,
            username: "Percy"
            img_url: facebook.com/person/profile_pic.jpg
          },
          2: {
            id: 2,
            username: "Guy"
            img_url: facebook.com/fakeguy/profile_pic.jpg
          },
          3: {
            id: 4,
            username: "Randy"
            img_url: facebook.com/randomname/profile_pic.jpg
          },
        },
        cities: {
          1: {
            id: 1,
            name: "SF / Bay Area",
          },
          2: {
            id: 2,
            name: "Portland",
          },
        },
        events: {
          1: {
            id: 1,
            city_id: 1,
            host_id: 1,
            attendee_id: 0,
            location: "Boba Guys, Octavia St"
          },
          2: {
            id: 2,
            city_id: 2,
            host_id: 3,
            attendee_id: 1, 2
            location: "Coava Coffee Roasters, SE Grand Ave"
          },
          3: {
            id: 3,
            city_id: 2,
            host_id: 1,
            attendee_id: 2, 3
            location: "Stumptown Coffee Roasters, PDX"
          },
        },
      },
      errors: {
        login: ["Incorrect username/password combination"]
      },
      session: {
        currentUser: {
          id: 3,
          username: "randy5555"
          img_url: "facebook.com/randomname/profile_pic.jpg"
        }
      }
    }