```js
{
  entities: {
    pins: {
      1: {
        id: 1,
        body: "Check out this amazing recipe for homemade pizza!",
        title: "Homemade Pizza Recipe",
        altText: "Delicious homemade pizza with cheese and pepperoni",
        destinationLink: "https://example.com/homemade-pizza-recipe",
        photoUrl:"https://media.cntraveler.com/photos/5a9488dba566be4ab1b4696c/4:3/w_3556,h_2667,c_limit/Gioia-Pizzeria_SORAYA-MATOS_2018__MG_1278.jpg",
        authorId: 1,
        boardId: 1,
        createdAt: "2022-02-20T00:00:00.000Z"
      },
      2: {
        id: 2,
        body: "This is a great article on the benefits of meditation.",
        title: "Benefits of Meditation",
        photoUrl:"https://img.mensxp.com/media/content/2022/Oct/yoga-lotus-pose-meditation_635b7b1822f7c.jpeg",
        authorId: 1,
        boardId: 1,
        createdAt: "2022-02-20T00:00:00.000Z"
      },
    users: {
      11: {
        id: 11,
        username: "blue_macaw"       
      },
      25: {
        id: 25,
        username: "blue_toucan",
        bio: "I'm a bird",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
     boards: {
      1: {
        id: 1,
        name: "Travel",
        body: "Board for travel inspiration and tips",
        private: false,
        ownerId: 5,
        createdAt: "2022-02-20T12:34:56Z",
        pins: [1, 2]
      }
    },
     follows: {
      1: {
        id: 1,
        followerId: 1,
        followeeId: 2
      },
      2: {
        id: 2,
        followerId: 3,
        followeeId: 1
      },
      3: {
        id: 3,
        followerId: 2,
        followeeId: 3
      }
    }
  },
     savedPins: {
      1: {
        id: 1,
        userId: 11,
        pinId: 25
      },
      2: {
        id: 2,
        userId: 11,
        pinId: 37
      },
      3: {
        id: 3,
        userId: 25,
        pinId: 12
      }
    },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```