## HTML
* `GET /` `StaticPagesController#root`


## API Endpoints

### `users`
* `GET api/users/:userId` - returns a user and associated bills
* `POST api/users/` - creates new user

### `session`
* `POST api/session/` - logs in user
* `DELETE api/session/` - logs out user

### `friendships`
* `POST api/friendships/` - creates a new friendship
* `DELETE api/friendships/:friendshipId` - removes a friendship

### `bills`
* `POST api/bills/` - creates a new bill
* `DELETE api/bills/:billId` - removes a bill
* `GET api/bills/` - show all bills for user
* `GET api/bills/:billId` - show page for a bill
* `PATCH api/bills/:billId` - update a bill

### `payments`
* `POST api/payments/` - creates a payment
* `PATCH api/payments/:paymentId` - update a payment

### `comments`
* `POST api/:billId/comments/` - creates a new comment
* `DELETE api/comments/:commentId` - removes a comment
* `GET api/:billId/comments/` - show all comments for bill