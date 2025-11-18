# Task Manager API

A REST API I built for managing tasks and to-do lists. Started this as a personal project to practice Spring Boot and learn JWT authentication properly.

## What it does

- Create, read, update, delete tasks
- User registration and login with JWT tokens
- Set task priority (high, medium, low)
- Add due dates
- Filter tasks by status

## Tech Stack

- **Backend**: Spring Boot 3.x
- **Security**: Spring Security + JWT
- **Database**: MySQL
- **Testing**: JUnit, MockMVC
- **Build**: Maven

## Setup

1. Clone the repo
```bash
git clone https://github.com/arrojumanoj/task-manager-api.git
cd task-manager-api
```

2. Update `application.properties` with your MySQL credentials

3. Run the application
```bash
mvn spring-boot:run
```

API runs on `http://localhost:8080`

## API Endpoints

### Auth
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login and get JWT token

### Tasks
- `GET /api/tasks` - Get all tasks for logged-in user
- `POST /api/tasks` - Create new task
- `GET /api/tasks/{id}` - Get specific task
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task

## What I learned

- Implementing JWT authentication from scratch
- Writing unit tests for REST controllers
- Using Spring Data JPA repositories
- Handling exceptions properly in Spring Boot

## Future improvements

- Add task categories/tags
- Email notifications for due dates
- Shared tasks between users
- Docker deployment

## Notes

Still working on this project. The authentication works well but I want to add more features and improve the test coverage.
