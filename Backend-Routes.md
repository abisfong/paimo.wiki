# HTML
- `GET /` `StaticPagesController#root`

# API Endpoints

## All routes are protected accept for user signup

`users`
- `GET /api/users` 
  - returns information for a set of users
  - can only be used for searches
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
- `GET /api/users/:userId/transactions`
  - returns transactions of the specified user
  - logged in user must match `:userId`
- `GET /api/users/:userId/friends/transactions`
  - returns transactions of friends of the specified user
  - logged in user must match `:userId`
- `POST /api/transactions`
  - transaction creation
- `DELETE /api/transactions/:id`
  - delete transaction (only for request types)

`friends`
- `GET /api/users/:userId/friends`
  - returns friends of the specified user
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
- `POST /api/comments`
  - comment creation
- `DELETE /api/comments/:id`
  - delete comment

# BONUS

`notifications`
- `DELETE /api/notifications/:id`
  - delete notification