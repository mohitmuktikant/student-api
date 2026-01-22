# Students API

A simple REST API for managing student records built with Go and SQLite.

## Features

- ✅ Create students
- ✅ Retrieve all students
- ✅ Update student information
- ✅ Delete students
- ✅ Graceful server shutdown

## Project Structure

```
student-api/
├── cmd/
│   └── students-api/
│       └── main.go          # Application entry point
├── internal/
│   ├── config/
│   │   └── config.go        # Configuration management
│   ├── http/
│   │   └── handlers/
│   │       └── student/
│   │           └── student.go   # HTTP handlers
│   ├── storage/
│   │   ├── storage.go       # Storage interface
│   │   └── sqlite/
│   │       └── sqlite.go    # SQLite implementation
│   ├── types/
│   │   └── types.go         # Type definitions
│   └── utils/
│       └── response/
│           └── response.go  # Response utilities
├── config/
│   └── local.yaml           # Local configuration
├── go.mod                   # Go module definition
└── README.md                # This file
```

## Prerequisites

- Go 1.16 or higher
- SQLite3

## Setup

1. **Install dependencies:**

   ```bash
   go mod download
   ```

2. **Run the application:**
   ```bash
   go run cmd/students-api/main.go -config config/local.yaml
   ```

## API Endpoints

### Create Student

```
POST /api/students
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 20
}
```

### Get All Students

```
GET /api/students
```

### Update Student

```
PUT /api/students/:id
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "age": 21
}
```

### Delete Student

```
DELETE /api/students/:id
```

## Configuration

The application uses `config/local.yaml` for configuration. Key settings:

- `env`: Environment (dev/prod)
- `storage_path`: Path to SQLite database file
- `http_server.address`: Server address and port

## Error Handling

The application includes:

- Graceful shutdown with signal handling (Ctrl+C, SIGTERM)
- 5-second timeout for server shutdown
- Structured logging with slog

## Database Schema

The SQLite database contains a `students` table:

```sql
CREATE TABLE IF NOT EXISTS students (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT,
  email TEXT,
  age INTEGER
)
```

## Troubleshooting

### Port Already in Use

If you see "Fail to Start Server", the port (default 8082) is already in use. Update the port in `config/local.yaml`:

```yaml
http_server:
  address: "localhost:8083" # Change to an available port
```

### SQLite Driver Issues

If you get sqlite3 driver errors:

```bash
go get github.com/mattn/go-sqlite3
```

## Future Enhancements

- [ ] Add authentication
- [ ] Add validation for email format
- [ ] Add pagination for GetAllStudents
- [ ] Add database migration system
- [ ] Add comprehensive error responses
- [ ] Add CORS support
