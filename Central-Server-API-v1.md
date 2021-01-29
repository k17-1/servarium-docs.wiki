## `/api/v1/users/`
**PUT** `/api/v1/users/`

Creates a user.

- `username`: string
- `password`: string
- `email`: string

Response: TODO

## `/api/v1/users/avatar`
**POST** `/api/v1/users/avatar`

Add an avatar to the self. The request sends using `multipart/form-data`.

- `image`: blob.

Response: TODO

## `/api/v1/users/subscribe`
**POST** `/api/v1/users/subscribe`

Subscribe to the specified subserver.

- `subserver`: string.

Response: TODO

## `/api/v1/users/unsubscribe`
**POST** `/api/v1/users/unsubscribe`

Unsubscribe from the specified subserver.

- `subserver`: string.

Response: TODO
