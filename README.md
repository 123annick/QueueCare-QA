# QueueCare — Clinic Appointment System

A full-stack clinic appointment and queue management system built as a QA Engineering technical assessment.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 21 + Spring Boot 3.5 |
| Database | PostgreSQL 16 |
| Frontend | React 19 + Vite 8 |
| API Testing | Jest + Axios |
| UI Testing | Playwright |

---

## Prerequisites

Make sure the following are installed before running the project:

- Java 21 — https://adoptium.net
- Maven (via included wrapper — no install needed)
- Node.js 20+ — https://nodejs.org
- PostgreSQL 16 — https://www.postgresql.org/download
- A modern browser (Chrome recommended for UI tests)

---

## Database Setup

Open a PostgreSQL terminal and run:

```sql
CREATE DATABASE queuecare;
```

Then update `backend/src/main/resources/application.properties` with your credentials:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/queuecare
spring.datasource.username=your_username
spring.datasource.password=your_password
```

---

## How to Install Dependencies

### Backend
No manual install needed. Maven downloads dependencies automatically on first run.

### Frontend
```bash
cd frontend
npm install
```

### Tests
```bash
cd tests
npm install
npx playwright install
```

---

## How to Start the Application

### Step 1 — Start the backend

On Mac/Linux:
```bash
cd backend
./mvnw spring-boot:run
```

On Windows:
```bash
cd backend
.\mvnw spring-boot:run
```

Wait for:
```
Started BackendApplication in X seconds
Tomcat started on port 8080
```

### Step 2 — Start the frontend

Open a new terminal:
```bash
cd frontend
npm run dev
```

Frontend runs at: `http://localhost:5173`

---

## How to Run API Tests

Make sure the backend is running on port 8080, then:

```bash
cd tests
npm run test:api
```

---

## How to Run UI Tests

Make sure both the backend (port 8080) and frontend (port 5173) are running, then:

```bash
cd tests
npm run test:ui
```

To run all tests at once:
```bash
cd tests
npm test
```

---

## Environment Variables

All configuration is in `backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/queuecare
spring.datasource.username=postgres
spring.datasource.password=postgres
jwt.secret=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
jwt.expiration=86400000
server.port=8080
```

---

## Default Test Credentials

These are created automatically when you register via the app or Postman:

| Role | Email | Password |
|---|---|---|
| Patient | patient@test.com | password123 |
| Staff | staff@test.com | password123 |

---

## API Endpoints Reference

| Method | Endpoint | Access |
|---|---|---|
| POST | /api/auth/register | Public |
| POST | /api/auth/login | Public |
| POST | /api/appointments | All roles |
| GET | /api/appointments | All roles |
| GET | /api/appointments/{id} | All roles |
| PUT | /api/appointments/{id} | All roles |
| DELETE | /api/appointments/{id} | All roles |
| GET | /api/appointments/queue/today | Staff/Admin |
| PATCH | /api/appointments/{id}/serve | Staff/Admin |

---

## Project Structure

```
QueueCare-QA/
├── backend/                  # Spring Boot REST API
│   └── src/main/java/com/example/backend/
│       ├── controller/       # REST controllers
│       ├── service/          # Business logic
│       ├── entity/           # JPA entities
│       ├── repository/       # Spring Data repositories
│       ├── dto/              # Request/Response DTOs
│       ├── enums/            # Role, AppointmentStatus, QueueStatus
│       ├── exception/        # Custom exceptions + GlobalExceptionHandler
│       └── security/         # JWT filter, config, util
├── frontend/                 # React + Vite SPA
│   └── src/
│       ├── api/              # Axios instance
│       ├── context/          # Auth context
│       ├── pages/            # Login, Register, Dashboard, AppointmentForm, Queue
│       └── components/       # Navbar
└── tests/                    # Standalone test suite
    ├── api/                  # Jest + Axios API tests
    └── ui/                   # Playwright UI tests
```
