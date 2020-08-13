``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'neotheone',
        email: 'mranderson@gmail.com',
        friendsIds: [2, 25],
        pendingFriendsIds: [3],
        numberOfFriends: 2,
        numberOfPendingFriends: 1
      },
      2: {
        id: 2,
        username: 'streetrat',
        email: 'princeali@gmail.com'
        friendsIds: [1],
        pendingFriendsIds: [],
        numberOfFriends: 1,
        numberOfPendingFriends: 0
      },
      3: {
        id: 3,
        username: 'besttrainer',
        email: 'ash.ketchum@gmail.com'
        friendsIds: [],
        pendingFriendsIds: [1, 2], 
        numberOfFriends: 0,
        numberOfPendingFriends: 2
      }
    },
    bills: {
      1: {
        id: 1,
        description: "magic carpet ride",
        category: "travel",
        amount: 2.50,
        authorId: 2,
        payPartnerId: 10,
        commentIds: [1, 3, 5]
      },
      2: {
        id: 2,
        description: "pokeballs",
        category: "daily expenses",
        amount: 7,
        authorId: 2,
        payPartnerId: 151,
        commentIds: [2]
      },
      3: {
        id: 3,
        description: "blue pills",
        category: "mental health",
        amount: 100,
        authorId: 1,
        payPartnerId: 9,
        commentIds: []
      }
    },
    comments: {
      1: {
        id: 1,
        authorId: 2,
        billId: 2,
        content: "love it"
      },
      2: {
        id: 2,
        authorId: 1,
        billId: 1,
        content: "where's my money?"
      }
    },
    friends: {
      1: {
        id: 1,
        userId: 2,
        friendId: 1
      },
      2: {
        id: 2,
        userId: 1,
        friendId: 2
      }
    }
  },
  session: {
    currentUser: 1
  },
  errors: {
    userErrors: ["username cannot be blank", "password cannot be blank", "email cannot be blank"],
    sessionErrors: ["Incorrect username or password"],
    billErrors: ["Please select a split for your bill", "Please enter an amount"],
    commentErrors: ["Please write a message for your comment"]
  }
}
```