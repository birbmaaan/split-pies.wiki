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
* `PATCH /api/chirps/:id` - edits a bill
* `DELETE /api/chirps/:id` - remove a bill

### `comments`
* `POST /api/comments` - creates a comment

### `groups`
* `POST /api/groups` - creates a group
* `GET /api/users/:id/groups` - returns a user's groups
* `GET /api/users/:id/groups/:id` - returns a user's group
* `PATCH /api/users/:id/groups` - edits a group 
* `DELETE /api/users/:id/groups/:id` - removes a group