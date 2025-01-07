# API Endpoints

## 1. POST /login 
```http 
POST  /login
```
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

## 2. POST /user/createOrder/{userId}
```http
POST /user/createOrder/{userId}
```
- **Description**: Creating a new order by the user

### Request:
  - Body: request order object
Example Request
```
{
 "source": "place 1",
 "destination": "place 2",
 "userId": 1,
 "gpsCoordinates": "111, 122, 124",
 "vehicleType": "small",
 "prefferedTime": "2",
 "description": "Load details"
}
```

### Success Response:
  - Status: `201 Created`

### Error Response:
  - Status: `Error status code`
  - Body: error object.

Example Error Response:
```json
{
 "title": "Error title",
 "detail": "Error message",
 "statusCode": 500
}
```

## 3. GET /user/getOrder/{userId}
```http
GET /user/getOrder/{userId}
```
- **Description**: Return list created orders by the user

### Request:
  - Path: 
     - userId(Integer): 1

Example Request
```http
GET /user/getOrder/1
```

### Success Response:
  - Status: `200 Ok`
  - Body: List of order object

Example Response
```json
[{
  "orderId": 101,
  "userId": 1,
  "source": "place 1",
  "destination": "place 2",
  "gpsCoordinates": "111, 122, 124",
  "vehicleType": "small",
  "preferredTime": "2",
  "description": "Load details",
  "status": "created",
  "createdDate": "2025-01-07"
}]
```

### Error Response:
  - Status: `Error status code`
  - Body: error object.

Example Error Response:
```json
{
 "title": "Error title",
 "detail": "Error message",
 "statusCode": 500
}
```

