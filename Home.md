
# API Endpoints

## POST/login
- **Description**: Authenticates the user using the provided username and password.
### Request:
- **Query Parameters**:
  - **username** (string): The username of the user.
  - **password** (string): The password associated with the user.

Example Request (with query parameters in the URL):
```http
POST /login?username=john.doe&password=password123

### Response**:
  - Status: `200 OK`
  - Body: user objects.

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
