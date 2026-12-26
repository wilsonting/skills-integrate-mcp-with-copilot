# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Teacher-only student registration and unregistration
- Teacher login with credentials stored as salted password hashes

## Getting Started

1. Install the dependencies:

   ```
   pip install fastapi uvicorn
   ```

2. Configure teacher accounts. Copy `teachers.example.json` to `teachers.json`:

   ```
   cp src/teachers.example.json src/teachers.json
   ```

   Generate a salted password hash without putting the password in shell history:

   ```
   python -c 'from getpass import getpass; from src.app import hash_password; print(hash_password(getpass("Teacher password: ")))'
   ```

   Add an account to `src/teachers.json` using the generated hash:

   ```json
   {
     "teachers": [
       {
         "username": "teacher1",
         "password_hash": "pbkdf2_sha256$..."
       }
     ]
   }
   ```

   Keep `teachers.json` and its password hashes private; it is excluded from Git.

3. Run the application from the repository root:

   ```
   uvicorn src.app:app --reload
   ```

4. Open your browser and go to:
   - API documentation: http://localhost:8000/docs
   - Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                                                          |
| ------ | ----------------------------------------------------------------- | -------------------------------------------------------------------- |
| GET    | `/activities`                                                     | Get all activities and participants                                  |
| GET    | `/auth/status`                                                    | Check whether the current browser session is signed in as a teacher  |
| POST   | `/auth/login`                                                     | Sign in with a teacher username and password                         |
| POST   | `/auth/logout`                                                    | Sign out the current browser session                                 |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Register a student (teacher login required)                          |
| DELETE | `/activities/{activity_name}/unregister?email=student@mergington.edu` | Unregister a student (teacher login required)                    |

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
Teacher login sessions also expire after eight hours or when the server restarts.
