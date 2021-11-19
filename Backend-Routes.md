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
- `POST /api/session` 
  - login
- `DELETE /api/session`
  - logout

`transaction`
- `GET /api/transactions`
  - returns a set of transactions
- `POST /api/transactions`
  - transaction creation
- `DELETE /api/transactions/:id`
  - delete transaction (only for request types)

`friends`
- `GET /api/friends`
  - returns a set of friends for current user
- `POST /api/friends`
  - friend relationship creation
- `PATCH /api/friends`
  - update friend relationship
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