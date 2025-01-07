
# API Endpoints

## POST/login
- **Description**: Authenticates the user using the provided username and password.
### Request:
- **Body**:
  - **username** (string): The username of the user.
  - **password** (string): The password associated with the user.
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
