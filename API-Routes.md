# API Documentation

## USERS

- `GET /api/users`
  - Returns the user information for all signed up users
- `GET /api/users/:id`
  - Returns the user information for a single user

## SESSION

- `GET /api/session`
  - Returns the information for the current/logged in user
- `POST /api/users`
  - Signs up a new user and logs them in as the current user
- `POST /api/session`
  - Logs in a user with valid credentials
- `DELETE /api/session`
  - Logs out the current session user

## SHOPS

- `GET /api/shops`
  - Returns all of the shops
- `GET /api/shops/:shopId`
  - Returns the details of a shop specified by its id
- `POST /api/shops`
  - Creates and returns a new shop
- `PUT /api/shops/:shopId`
  - Updates and returns an existing shop
- `DELETE /api/shops/:shopId`
  - Deletes an existing shop and all of its corresponding items.

## ITEMS

- `GET /api/items`
  - Returns all relevant/filtered items
- `GET /api/items/:itemId`
  - Returns the details of an item specified by its id
- `POST /api/items`
  - Creates and returns a new item
- `PUT /api/items/:itemId`
  - Updates and returns an existing item
- `DELETE /api/items/:itemId`
  - Deletes an existing item
