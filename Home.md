# API Endpoints

## POST /login
- **Description**: Authenticates the user using the provided username and password.

### Request:
- **Query Parameters**:
  - **username** (string): The username of the user.
  - **password** (string): The password associated with the user.

Example Request (with query parameters in the URL):
```http
POST /login?username=john.doe&password=password123
```
### Success Response:
  - Status: `200 OK`
  - Body: user object.

Example Response:
```json
{
"name":"example"
 "email": "example@gmail.com"
 "personId": 1
 "userId": 1
 "driverId": 1
 "personType": "user"
}
```
### Error Response:
  - Status: `Error status code`
  - Body: error object.

Example Response:
```json
{
 "error": "Invalid credential"
}
```

