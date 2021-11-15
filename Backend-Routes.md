# HTML
- `GET /` `StaticPagesController#root`

# API Endpoints

## All routes are protected accept for user signup

`users`
- `GET /api/users` 
  - returns information for a set of users
  - can only be used for searches
- `GET /api/users/:id` 
  - returns information for a user
- `POST /api/users`
  - user signup
- `PATCH /api/users`
  - user account information edit
- `DELETE /api/users/:id`
  - user account deletion

`session`
- `POST /api/chirps` 
  - login
- `DELETE /api/session`
  - logout

`payments`
- `GET /api/payments` 
  - returns information for a set of payments
- `GET /api/payments/:id`
  - returns information for a payment
- `POST /api/payments`
  - payment creation

`requests`
- `GET /api/requests` 
  - returns information for a set of requests
- `GET /api/requests/:id`
  - returns information for a request
- `POST /api/requests`
  - request creation
- `DELETE /api/requests/:id`
  - delete request

`cards`
- `GET /api/cards/:id`
  - returns information for a card
  - signed in user must be owner of card
- `POST /api/cards`
  - card creation
- `DELETE /api/cards/:id`
  - delete card

`bank_accounts`
- `GET /api/cards/:id`
  - returns information for a bank account
  - signed in user must be owner of bank account
- `POST /api/bank_accounts`
  - bank account creation
- `DELETE /api/bank_account/:id`
  - delete bank account

`friends`
- `GET /api/friends` 
  - returns information for a set of friend relationships
- `GET /api/friends/:id`
  - returns information for a friend relationship
- `POST /api/friends`
  - friend relationship creation
- `DELETE /api/requests/:id`
  - delete friend relationship

`likes`
- `GET /api/likes` 
  - returns information for a set of likes
- `GET /api/likes/:id`
  - returns information for a like
- `POST /api/likes`
  - like creation
- `DELETE /api/likes/:id`
  - unlike

`comments`
- `GET /api/comments` 
  - returns information for a set of comments
- `GET /api/comments/:id`
  - returns information for a comment
- `POST /api/likes`
  - comment creation
- `DELETE /api/likes/:id`
  - delete comment

`notifications`
- `GET /api/notifications` 
  - returns information for a set of notifications
- `GET /api/notifications/:id`
  - returns information for a notification
- `POST /api/likes`
  - notification creation
- `DELETE /api/likes/:id`
  - delete notification