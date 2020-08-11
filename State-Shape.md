``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'neotheone',
        email: 'mranderson@gmail.com'
      },
      2: {
        id: 2,
        username: 'streetrat',
        email: 'princeali@gmail.com'
      },
      3: {
        id: 3,
        username: 'besttrainer',
        email: 'ash.ketchum@gmail.com'
      }
    },
    bills: {
      1: {
        id: 1,
        description: "magic carpet ride",
        category: "travel",
        amount: 2.50,
        authorId: 2,
        payPartnerId: 10
      },
      2: {
        id: 2,
        description: "pokeballs",
        category: "daily expenses",
        amount: 7,
        authorId: 2,
        payPartnerId: 151
      },
      3: {
        id: 3,
        description: "blue pills",
        category: "mental health",
        amount: 100,
        authorId: 1,
        payPartnerId: 9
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