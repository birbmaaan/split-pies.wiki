## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the a user's information, including bills, transactions, comments, and friends
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `bills`
* `GET /api/bills` - returns relevant bills (filtered by `data`/`params`)
* `GET /api/bills/:id` - returns a bill's details
* `POST /api/bills` - creates a bill
* `PATCH /api/bills/:id` - edits a bill
* `DELETE /api/bills/:id` - remove a bill

### `comments`
* `POST /api/comments` - creates a comment

### `friends`
* `POST /api/friends` - creates a new friend
# `DELETE /api/friends` - unfriends a friend

### `groups`
* `POST /api/groups` - creates a group
* `GET /api//groups` - returns a user's groups
* `GET /api/groups/:id` - returns a user's group
* `PATCH /api/groups` - edits a group 
* `DELETE /api/groups/:id` - removes a group