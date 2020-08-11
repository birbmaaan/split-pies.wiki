```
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
        author_id: 2,
        other_user_id: 10
      },
      2: {
        id: 2,
        description: "pokeballs",
        category: "daily expenses",
        amount: 7,
        author_id: 2,
        other_user_id: 151
      },
      3: {
        id: 3,
        description: "blue pills",
        category: "mental health",
        amount: 100,
        author_id: 1,
        other_user_id: 9
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 2,
        bill_id: 2,
        content: "love it"
      },
      2: {
        id: 2,
        author_id: 1,
        bill_id: 1,
        content: "where's my money?"
      }
    }
  },
  session: {
    currentUser: 1
  },
  errors: {
    userErrors: [],
    sessionErrors: [],
    billErrors: [],
    commentErrors: []
  }
}
```