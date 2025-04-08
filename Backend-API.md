## API Documentation

This document describes the REST API available for the system.

### Base URL

The base URL for all endpoints is:
`/api/v1`

### Health Check Endpoint

#### `GET /api/v1/healthz`

This endpoint is used to check the health status of the application. It checks the overall system health, including the database.

**Response:**

- **200 OK**: The system and database are healthy.
```json
{
  "status": "ok"
}
```
- **500 Internal Server Error**: The system or database is not healthy.
```json

{
  "status": "error",
  "message": "Database is not healthy"
}
```

Example Request:
```bash
GET /api/v1/healthz
```
Example Response (Success):
```json
{
  "status": "ok"
}
```
Example Response (Failure):
```json
{
  "status": "error",
  "message": "Database is not healthy"
}
```

### Authentication Endpoints
#### POST `/api/v1/auth/login`
This endpoint allows users to log in by providing their username and password.

Request Body:

```json
{
  "username": "string",
  "password": "string"
}
```
- **username**: The username of the user.

- **password**: The password of the user.

Response:
**200 OK**: Login was successful.

```json
{
  "message": "Login successful for username"
}
```
Example Request:
```bash
POST /api/v1/auth/login
Content-Type: application/json
{
  "username": "john_doe",
  "password": "secretpassword"
}
```
Example Response (Success):
```json
{
  "message": "Login successful for john_doe"
}
```

#### `POST /api/v1/auth/register`
This endpoint allows new users to register by providing a username and password.

Request Body:
```json
{
  "username": "string",
  "password": "string"
}
```
- **username**: The username of the user to be registered.
- **password**: The password of the user to be registered.

Response:

**201 Created**: User was successfully registered.

```json
{
  "message": "User username registered"
}
```
Example Request:
```bash
POST /api/v1/auth/register
Content-Type: application/json
{
  "username": "john_doe",
  "password": "newpassword"
}
```
Example Response (Success):
```json
{
  "message": "User john_doe registered"
}
```