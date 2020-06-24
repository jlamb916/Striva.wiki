```js
{
  entities: {
    users: {
      6: {
        id: 6,
        username: flash123,
        email: flash123@gmail.com,
      },
      7: {
        id: 7,
        username: speedster421,
        email: speedster421@gmail.com,
        followingsIds: [6, 8],
        followersIds: [6, 8],
        activitiesIds: [2],
        commentsIds: [2],
        kudosIds: [1, 6],
      },
      8: {
        id: 8,
        username: ligtningjuice0,
        email: lightningjuice@gmail.com,
        followingsIds: [6, 7],
        followersIds: [6, 7],
        activitiesIds: [3],
        commentsIds: [],
        kudosIds: [2, 5],
      }
    },
    routes: {
      1: {
        id: 1,
        name: "loops around park",
        transportation: "running",
        distance: "0.5",
        time: "10:05",
        elevation: 50,
        image_url: "www.google.api.com",
        userId: 6,
      },
      2: {
        id: 2,
        name: "bayside route",
        transportation: "biking",
        distance: "7.2",
        time: "2:00:12",
        elevation: 140,
        image_url: "www.google.api.com",
        userId: 7,
        },
    },
    activities: {
      1: {
        id: 1,
        title: "morning run",
        description: "a quick run before breakfast",
        sport: "running",
        distance: "0.5",
        time: "10:05",
        userId: 6,
      },
      2: {
        id: 2,
        title: "afternoon ride",
        description: "went for a bikeride after dinner!",
        sport: "biking",
        distance: "3.0",
        time: "20:00",
        userId: 7,
      },
      3: {
        id: 3,
        title: "marathon",
        description: "just ran a marathon",
        sport: "running",
        distance: "20.0",
        time: "05:43:00",
        userId: 8,
    },
    Followers: {
      1: {
         id: 1,
         userId: 6,
         followingId: 7,
      },
      2: {
         id: 2
         userId: 7,
         followingId: 6,
      },
    },
    Kudos: {
      1: {
         id: 1,
         userId: 6,
         activitiesId: 1,
      },
      2: {
         id: 2
         userId: 7,
         activities: 2,
      },
    },
    Comments: {
      1: {
        id: 1,
        comment: "Great bike ride!",
        userId: 6,
        activitiesId: 2,
      },
      2: {
        id: 2,
        comment: "Woah, great finish at the marathon",
        userId: 7,
        activitiesId: 3,
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Username taken"],
    activitiesForm: ["Input fields cannot be blank"],
    commentsForm: ["Comments field cannot be blank"],
  },
  session: { currentUserId: 6 }
}
```