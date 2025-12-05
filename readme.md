# RealWorld Backend Example 

> A comprehensive Golang/Gin backend implementation that adheres to the [RealWorld](https://github.com/gothinkster/realworld) API specification, demonstrating industry-standard patterns including CRUD operations, authentication, routing, pagination, and advanced architectural practices.

## Overview

This backend application is a reference implementation built with **Go** and the **Gin** web framework, showcasing production-ready patterns and best practices for RESTful API development.

## Integration Context

This backend API is designed to integrate with the **react-redux-realworld-example-app** frontend. The backend exposes RESTful API endpoints that the React/Redux frontend application consumes. This project serves as a reference implementation for testing module assignments.

## Directory Structure

```
.
├── gorm.db                 # SQLite database file
├── hello.go                # Application entry point
├── common/
│   ├── utils.go            # Utility helper functions
│   └── database.go         # Database connection and configuration manager
├── users/
│   ├── models.go           # User data models and database operations
│   ├── serializers.go      # Response serialization and formatting
│   ├── routers.go          # Route handlers and business logic
│   ├── middlewares.go      # HTTP middleware for request/response processing
│   └── validators.go       # Request validation and JSON binding
├── articles/
│   ├── models.go           # Article data models and database operations
│   ├── serializers.go      # Article response serialization
│   ├── routers.go          # Article route handlers
│   ├── validators.go       # Article request validation
│   └── unit_test.go        # Article unit tests
└── scripts/
    ├── coverage.sh         # Code coverage analysis script
    └── gofmt.sh            # Code formatting script
```

## Getting Started

### Prerequisites

- **Go 1.13 or higher** - [Installation guide](https://golang.org/doc/install)
- Standard Go environment variables configured according to [official guidance](https://golang.org/doc/install#install)
- Write permissions in the parent directory (for SQLite database creation)

### Installation

From the project root directory, execute the following commands in sequence:

```bash
# Resolve project dependencies
go mod download

# Update go.mod and go.sum files
go mod tidy

# Compile all packages to verify build integrity
go build ./...
```

### Running the Server

Start the API server using one of the following methods:

```bash
# Method 1: Direct execution
go run hello.go

# Method 2: Build and execute binary
go build -o realworld-server hello.go
./realworld-server
```

The server will listen on `http://localhost:8080` by default.

### API Endpoints

| Endpoint        | Description           | Response              |
| --------------- | --------------------- | --------------------- |
| `GET /api/ping` | Health check endpoint | `{"message": "pong"}` |

**Base URL**: `http://localhost:8080/api`

### Cross-Origin Resource Sharing (CORS)

When running the React/Redux frontend on a different port (e.g., `http://localhost:4100`), configure CORS to permit cross-origin requests. Update the CORS middleware configuration in the application as required.

## Testing

### Running Tests

Execute the test suite using the following commands:

```bash
# Execute all tests
go test ./...

# Execute tests with coverage analysis
go test ./... -cover

# Execute tests with verbose output and coverage metrics
go test -v ./... -cover
```

### Test Coverage Status

| Package    | Status           | Notes                                   |
| ---------- | ---------------- | --------------------------------------- |
| `common`   | Partial coverage | Basic utilities and database operations |
| `users`    | Partial coverage | User models and authentication logic    |
| `articles` | No coverage      | Tests pending implementation            |

**Known Issues**: Some tests may fail due to validator library version compatibility. Test coverage expansion is in progress as part of the testing module assignment.

## Database

### Configuration

The application uses **SQLite** as the database engine with **GORM** as the Object-Relational Mapping (ORM) framework. This configuration provides a lightweight, file-based persistence layer suitable for development and testing scenarios.

### Database Initialization

The database file (`gorm.db`) is created automatically upon first application execution. The default location is `./../gorm.db` relative to the application entry point. Ensure appropriate write permissions are available in the parent directory.

## Project Structure

Each domain module follows a consistent pattern:

- **models.go** - Data models and database operations
- **serializers.go** - Response formatting and JSON transformation
- **routers.go** - HTTP route handlers and business logic
- **validators.go** - Request validation and data binding
- **middlewares.go** - Request/response middleware (where applicable)
