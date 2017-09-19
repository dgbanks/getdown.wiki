    {
      entities: {
        users: {
          1: {
            id: 1,
            username: larry,
            author_id: 11,
          },
          2: {
            id: 2,
            username: jane,
            author_id: 25,
        
          },
          3: {
            id: 3,
            username: stu,
            author_id: 25,
          }
        },
        groups: {
          1: {
            id: 1,
            name: "Book club"
          }
          2: {
            id: 2,
            name: "Mountain Bikers"
           },
          3: {
            id: 3,
            name: "Homeless People"
          }
        },
        events: {
          1: {
            id: 1,
            name: "Sleeping"
            group_id: 3
          },
          2: {
            id: 2,
            name: "Weekly Meeting",
            group_id: 1
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password"],
      },
      session: {
        currentUser: {
          id:1,
          username: larry,
          img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
        }
      }
    }