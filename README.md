# Flask REST API

A simple RESTful API built with Flask and Flask-RESTful for managing user data with SQLite database.

## Features

- RESTful API endpoints for user management
- SQLite database integration with SQLAlchemy ORM
- CRUD operations (Create, Read, Update, Delete)
- Input validation and error handling
- JSON serialization with Flask-RESTful marshalling

## Technologies Used

- Flask 3.1.2
- Flask-RESTful 0.3.10
- Flask-SQLAlchemy 3.1.1
- SQLAlchemy 2.0.45
- SQLite

## Installation

1. Clone the repository
2. Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Initialize the database:
   ```bash
   python create_db.py
   ```

## Usage

Start the development server:
```bash
python api.py
```

The API will be available at `http://127.0.0.1:5000/`

## API Endpoints

### Get All Users
- **GET** `/api/users/`
- Returns a list of all users

### Create User
- **POST** `/api/users/`
- Request body:
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com"
  }
  ```

### Get Single User
- **GET** `/api/users/<id>`
- Returns a specific user by ID

### Update User
- **PATCH** `/api/users/<id>`
- Request body:
  ```json
  {
    "name": "Jane Doe",
    "email": "jane@example.com"
  }
  ```

### Delete User
- **DELETE** `/api/users/<id>`
- Deletes a specific user by ID

## Database Schema

### User Model
- `id`: Integer (Primary Key)
- `name`: String(80) (Unique, Not Null)
- `email`: String(120) (Unique, Not Null)

## Project Structure

```
Flask-API/
├── api.py           # Main application file with API endpoints
├── create_db.py     # Database initialization script
├── requirements.txt # Python dependencies
└── instance/
    └── database.db  # SQLite database file (created after initialization)
```

## Development

The application runs in debug mode by default. To disable debug mode, modify the last line in [api.py](api.py:85):
```python
app.run(debug=False)
```
