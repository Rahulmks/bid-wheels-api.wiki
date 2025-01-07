
# API Endpoints

## POST/login
- **Description**: Authenticate username and Password.
- **Response**:
  - Status: `200 OK`
  - Body: An array of user objects.

Example Response:
```json
  {
    "personId": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "userType": "driver"
    "userId": 1
    "personId": 1
  }
