# Schema
## `/api/v1/users/`
**PUT** `/api/v1/users/`

Creates a user.

- `username`: string
- `password`: string
- `email`: string

Response data: [`User`](#User)

## `/api/v1/users/avatar`
**POST** `/api/v1/users/avatar`

Add an avatar to the self. The request sends using `multipart/form-data`.

- `image`: blob.

Response data: empty object

## `/api/v1/users/subscribe`
**POST** `/api/v1/users/subscribe`

Subscribe to the specified subserver.

- `subserver`: string.

Response data: empty object

## `/api/v1/users/unsubscribe`
**POST** `/api/v1/users/unsubscribe`

Unsubscribe from the specified subserver.

- `subserver`: string.

Response data: empty object

# Types
## User
- username: `string`,
- avatar: `string|null`,
- karma: number,
- lang: string,
- registration: date (UTC) in format DD/MM/YY

Example:
```json
{
  "username": "Andrey",
  "avatar": null,
  "karma": -10,
  "lang": "ru",
  "registration": "10/02/21"
}
```
