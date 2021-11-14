```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "John Doe",
        username: "jdoe"
      },
      2: {
        id: 2,
        name: "Ed Eddy",
        username: "ededdy"
      },
      3: {
        id: 3,
        name: "Bike Bad",
        username: "badbike"
      }
    },
    payments: {
      78: {
        id: 78,
        payerId: 1,
        payeeId: 3,
        amount: 64.21,
        body: "we do a bit of bamboozling",
        sticker: null,
        createdAt: 1292869231
      },
      145: {
        id: 145,
        payerId: 3,
        payeeId: 2,
        amount: 5,
        body: "burrito",
        sticker: "https://aws.amazon.com/username/burrito.gif",
        createdAt: 1292869231
      }
    },
    requests: {
      96: {
        id: 96,
        requesterId: 2,
        requesteeId: 1,
        amount: 25,
        body: "Hangout with @badbike",
        sticker: null,
        createdAt: 1293069231
      }
    },
    friends: {
      1022: {
        id: 1022,
        user1Id: 289,
        user2Id: 487
      },
      1259: {
        id: 1259,
        user1Id: 289,
        user2Id: 985
      }
    },
    likes: { 
      524: {
        paymentId: 524,
        count: 5,
        userIds: Set([42, 34, 58, 91, 77])
      },
      145: {
        paymentId: 145,
        count: 3,
        userIds: Set([1, 3, 2])
      }
    },
    comments: {
      662: {
        id: 662,
        userId: 12,
        paymentId: 567,
        body: "boof",
        createdAt: 1295069231
      },
      432: {
        id: 432,
        userId: 1,
        paymentId: 1235,
        body: "idk about this one 👀"
        createdAt: 1297069231
      },
    },
    notifications: {
      34: {
        id: 34,
        body: "RandomUser wants to be your friend",
        type: "FriendRequest",
        data: "{ userId: 293 }"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    payment: ["Payment body cannot be blank"]
  },
  sessions: { currentUserId: 1 }
}
```