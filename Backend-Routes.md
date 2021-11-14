# HTML
- `GET /` `StaticPagesController#root`

# API Endpoints
`users`
- `GET /api/users` 
  - returns the information for users
  - can only be used for searches
- `POST /api/users`
  - user signup
- `PATCH /api/users`
  - user account information edit
- `DELETE /api/users`
  - user account deletion

`session`
- `POST /api/chirps` 
  - login
- `DELETE /api/session`
  - logout

``