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

`transaction`
- `GET /api/transactions` 
  - returns information for a set of transactions
- `GET /api/transactions/:id`
  - returns information for a transaction
- `POST /api/transactions`
  - request creation
- `DELETE /api/transactions/:id`
  - delete transaction

`friends`
- `GET /api/friends?user_id=num` 
  - returns information for a set of friend relationships
- `POST /api/friends`
  - friend relationship creation
- `DELETE /api/requests/:id`
  - delete friend relationship

`likes`
- `POST /api/likes`
  - like creation
- `DELETE /api/likes/:id`
  - unlike

`comments`
- `POST /api/likes`
  - comment creation
- `DELETE /api/likes/:id`
  - delete comment

# BONUS

`notifications`
- `DELETE /api/notifications/:id`
  - delete notification