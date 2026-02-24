# Web Server From Scratch

A simple HTTP web server built from scratch in Go implementing a RESTful user management API with in-memory storage.

## Features

- RESTful API endpoints for user CRUD operations
- In-memory user storage with thread-safe access
- Built using only Go standard library

## API Endpoints

- `GET /` - Returns "Hello World"
- `POST /users` - Create a new user
- `GET /users/{id}` - Retrieve a user by ID
- `DELETE /users/{id}` - Delete a user by ID

## Running the Server

```bash
go run main.go
```

The server will start on `http://localhost:8080`

## Example Usage

**Create a user:**
```bash
curl -X POST http://localhost:8080/users -H "Content-Type: application/json" -d '{"name":"John Doe"}'
```

**Get a user:**
```bash
curl http://localhost:8080/users/1
```

**Delete a user:**
```bash
curl -X DELETE http://localhost:8080/users/1
```

## Requirements

- Go 1.26.0 or higher
