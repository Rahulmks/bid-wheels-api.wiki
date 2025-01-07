
# API Endpoints

## GET /users
- **Description**: Retrieves a list of users from the database.
- **Response**:
  - Status: `200 OK`
  - Body: An array of user objects.

Example Response:
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  }
]
