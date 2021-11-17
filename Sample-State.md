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
      },
      allIds: [ 1, 2, 3 ]
    },
    transactions: {
      78: {
        id: 78,
        payerId: 1,
        payeeId: 3,
        type: true,
        amount: 6421,
        body: "we do a bit of bamboozling",
        sticker: null,
        createdAt: 1292869231
      },
      145: {
        id: 145,
        payerId: 3,
        payeeId: 2,
        type: true,
        amount: 500,
        body: "burrito",
        sticker: "https://aws.amazon.com/username/burrito.gif",
        createdAt: 1292869231
      },
      96: {
        id: 96,
        payerId: 2,
        payeeId: 1,
        type: false,
        amount: 25,
        body: "Hangout with @badbike",
        sticker: null,
        createdAt: 1293069231
      },
      allIds: [ 78, 96, 145 ]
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
      },
      allIds: [ 1022, 1259 ]
    },
    likes: { 
      524: {
        id: 524,
        paymentId: 5,
        userId: 245
      },
      1230: {
        id: 1230,
        paymentId: 145,
        userId: 3
      },
      allIds: [ 524, 1230 ]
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
      allIds: [ 662, 432 ]
    },
    notifications: {
      34: {
        id: 34,
        body: "RandomUser wants to be your friend",
        type: "FriendRequest",
        data: "{ userId: 293 }"
      },
      allIds: [ 34 ]
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    payment: ["Payment body cannot be blank"],
    comment: ["Comment body cannot be blank"]
  },
  sessions: { currentUserId: 1 }
}
```