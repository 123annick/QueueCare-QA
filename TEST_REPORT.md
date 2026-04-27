# TEST_REPORT.md — QueueCare QA Assessment

---

## 1. What You Built

### Stack & Architecture

QueueCare is a full-stack clinic appointment and queue management system.

**Backend — Java 21 + Spring Boot 3.5**
- REST API with 9 endpoints covering authentication, appointment CRUD, and queue management
- Spring Security with stateless JWT authentication
- Role-based access control — PATIENT, STAFF, ADMIN
- PostgreSQL 16 database via Spring Data JPA
- Global exception handler returning structured JSON errors with correct HTTP status codes
- Lombok for boilerplate reduction

**Frontend — React 19 + Vite 8**
- Single-page application with React Router
- Auth context using localStorage for token persistence
- Axios interceptor automatically attaches Bearer token to all requests
- All interactive elements use `data-testid` attributes for stable test selectors
- Colored status badges (SCHEDULED=blue, CANCELLED=red, COMPLETED=green, WAITING=orange, SERVED=green)

**Test Suite — Jest + Axios + Playwright**
- API tests: Jest + Axios calling the live backend over HTTP (black-box)
- UI tests: Playwright automating real browser flows
- Both suites are independent of framework internals

**Key Design Decisions**
- Queue number is auto-assigned per date on appointment creation using `countByAppointmentDate`
- Duplicate booking prevention checks for same patient + same date + non-cancelled status
- Past date validation on both create and update
- Staff/Admin role check is enforced in the service layer, not just the controller
- JWT token carries both email and role claims to avoid extra DB lookups per request

---

## 2. What You Tested

### API — Coverage Summary

| Category | Scenario | Tested | Result |
|---|---|---|---|
| Happy Path | Register new user | ✅ | 200 + token returned |
| Happy Path | Login valid credentials | ✅ | 200 + token returned |
| Happy Path | Create appointment + queue number assigned | ✅ | 200 + queueNumber=1 |
| Happy Path | Fetch all appointments (patient filtering) | ✅ | 200 + own appointments only |
| Happy Path | Fetch all appointments (staff sees all) | ✅ | 200 + all appointments |
| Happy Path | Fetch single appointment by ID | ✅ | 200 + correct data |
| Happy Path | Update appointment | ✅ | 200 + updated fields |
| Happy Path | Cancel appointment | ✅ | 204 No Content |
| Happy Path | Staff marks patient as served | ✅ | 200 + SERVED + COMPLETED |
| Happy Path | View today's queue | ✅ | 200 + ordered list |
| Negative | Login wrong password | ✅ | 404 Invalid email or password |
| Negative | Login non-existent email | ✅ | 404 Invalid email or password |
| Negative | Register missing name | ✅ | 400 Name is required |
| Negative | Register duplicate email | ✅ | 400 Email already in use |
| Negative | Access endpoint no token | ✅ | 401 Authentication required |
| Negative | Access endpoint invalid token | ✅ | 401 Authentication required |
| Negative | Patient accesses another patient's appointment | ✅ | 403 Access denied |
| Negative | Patient tries to mark as served | ✅ | 403 Access denied |
| Negative | Fetch non-existent appointment ID | ✅ | 404 Appointment not found |
| Edge Case | Book appointment in the past | ✅ | 400 Appointment date cannot be in the past |
| Edge Case | Duplicate booking same day | ✅ | 400 You already have an appointment on this date |
| Edge Case | Reschedule to past date | ✅ | 400 Appointment date cannot be in the past |
| Edge Case | Cancel already-cancelled appointment | ✅ | 400 Appointment is already cancelled |
| Edge Case | Mark already-served patient as served again | ✅ | 400 Patient is already marked as served |
| Edge Case | Re-book after cancellation on same day | ✅ | 200 Allowed |

### UI — Coverage Summary

| Scenario | Tested | Result |
|---|---|---|
| Empty login form submission | ✅ | Error shown in red |
| Login with invalid credentials | ✅ | Error shown in red |
| Login with valid credentials | ✅ | Redirects to dashboard |
| Register as patient | ✅ | Redirects to dashboard |
| Register as staff | ✅ | Queue link appears in navbar |
| Empty appointment form submission | ✅ | Error shown in red |
| Book new appointment | ✅ | Appears in dashboard as SCHEDULED |
| Edit appointment | ✅ | Changes reflected immediately |
| Cancel appointment | ✅ | Status changes to CANCELLED |
| Staff views all appointments with patient names | ✅ | Patient column visible |
| Staff views today's queue | ✅ | Queue page loads with correct data |
| Logout | ✅ | Redirects to login |

### What Was Skipped

- **Invalid date format** — the browser date picker enforces valid date format natively so this cannot be submitted as free text via the UI. Tested at API level only.
- **Password strength validation** — out of scope for this assessment, no requirements specified.
- **Concurrent booking race conditions** — would require load testing tools, out of scope.

---

## 3. What You Automated

| Scenario Type | Approach | Reason |
|---|---|---|
| All happy path API flows | Automated (Jest) | Repeatable, fast, runs on every change |
| All negative API cases | Automated (Jest) | Critical correctness checks |
| All edge case API flows | Automated (Jest) | These are the most likely real-world failure modes |
| Login/register UI flows | Automated (Playwright) | Core user journey, must always work |
| Appointment create/edit/cancel UI | Automated (Playwright) | Primary feature, high regression risk |
| Queue page UI | Automated (Playwright) | Staff-only flow, easy to break with role changes |
| Manual Postman testing | Manual | Used to generate evidence screenshots and explore unexpected behaviour |

The line between automated and manual was drawn based on stability and value. Automated tests cover all scenarios that are deterministic and repeatable. Postman was used manually to generate visual evidence and to explore edge cases interactively before encoding them into the automated suite.

---

## 4. Postman API Evidence

### Authentication — Happy Path

**Register new user — 200 OK**
![Register Success](TEST_EVIDENCE/auth/register_success.png)

**Login valid credentials — 200 OK**
![Login Success](TEST_EVIDENCE/auth/login_success.png)

---

### Authentication — Negative Cases

**Login with wrong password — 404 Not Found**
![Login Wrong Password](TEST_EVIDENCE/auth/login_wrong_password.png)

**Login with non-existent email — 404 Not Found**
![Login Nonexistent Email](TEST_EVIDENCE/auth/login_nonexistent_email.png)

**Register with missing fields — 400 Bad Request**
![Register Missing Fields](TEST_EVIDENCE/auth/register_missing_fields.png)

**Register with duplicate email — 400 Bad Request**
![Register Duplicate Email](TEST_EVIDENCE/auth/register_duplicate_email.png)

---

### Appointments — Happy Path

**Create appointment with queue number assigned — 200 OK**
![Create Appointment](TEST_EVIDENCE/appointments/create_appointment.png)

**Get all appointments as patient (own only) — 200 OK**
![Get All Appointments Patient](TEST_EVIDENCE/appointments/get_all_appointments_patient.png)

**Get single appointment by ID — 200 OK**
![Get Appointment By ID](TEST_EVIDENCE/appointments/get_appointment_by_id.png)

**Update appointment — 200 OK**
![Update Appointment](TEST_EVIDENCE/appointments/update_appointment.png)

**Register staff user — 200 OK**
![Register Staff](TEST_EVIDENCE/appointments/register_staff.png)

**Staff marks patient as served — 200 OK (SERVED + COMPLETED)**
![Mark As Served](TEST_EVIDENCE/appointments/mark_as_served.png)

**Staff views today's queue — 200 OK**
![Get Today Queue](TEST_EVIDENCE/appointments/get_today_queue.png)

---

### Appointments — Negative Cases

**No token — 401 Unauthorized**
![No Token](TEST_EVIDENCE/appointments/no_token.png)

**Invalid token — 401 Unauthorized**
![Invalid Token](TEST_EVIDENCE/appointments/invalid_token.png)

**Patient accesses another patient's appointment — 403 Forbidden**
![Patient Cannot Access](TEST_EVIDENCE/appointments/patient_cannot_serve.png)

**Patient tries to mark as served — 403 Forbidden**
![Patient Cannot Serve](TEST_EVIDENCE/appointments/patient_cannot_serve.png)

**Fetch non-existent appointment — 404 Not Found**
![Appointment Not Found](TEST_EVIDENCE/appointments/appointment_not_found.png)

---

### Appointments — Edge Cases

**Book appointment in the past — 400 Bad Request**
![Past Date](TEST_EVIDENCE/edge_cases/past_date.png)

**Duplicate booking same day — 400 Bad Request**
![Duplicate Booking](TEST_EVIDENCE/edge_cases/duplicate_booking.png)

**Cancel already-cancelled appointment — 400 Bad Request**
![Cancel Already Cancelled](TEST_EVIDENCE/edge_cases/cancel_already_cancelled.png)

**Mark already-served patient as served again — 400 Bad Request**
![Already Served](TEST_EVIDENCE/edge_cases/already_served.png)

**Cancel appointment — 204 No Content**
![Cancel Appointment](TEST_EVIDENCE/appointments/cancel_appointment.png)

---

## 5. UI Evidence

### Authentication UI

**Empty login form — validation error in red**
![UI Login Empty](TEST_EVIDENCE/ui/ui_login_empty.png)

**Login with wrong credentials — error in red**
![UI Login Error](TEST_EVIDENCE/ui/ui_login_error.png)

**Register form filled as Staff**
![UI Register Staff](TEST_EVIDENCE/ui/ui_register_staff.png)

---

### Dashboard UI

**Patient dashboard — appointments with colored status badges**
![UI Dashboard](TEST_EVIDENCE/ui/ui_dashboard.png)

**Staff dashboard — all appointments with Patient column visible**
![UI Staff Dashboard](TEST_EVIDENCE/ui/ui_staff_dashboard.png)

---

### Appointment Form UI

**New appointment form — empty**
![UI Appointment Form](TEST_EVIDENCE/ui/ui_appointment_form.png)

**Empty form submission — validation error in red**
![UI Form Empty Error](TEST_EVIDENCE/ui/ui_form_empty_error.png)

**Dashboard after booking — appointment appears as SCHEDULED**
![UI Appointment Created](TEST_EVIDENCE/ui/ui_appointment_created.png)

**Edit appointment form — pre-filled with existing data**
![UI Edit Appointment](TEST_EVIDENCE/ui/ui_edit_appointment.png)

**Dashboard after update — doctor name changed**
![UI Appointment Updated](TEST_EVIDENCE/ui/ui_appointment_updated.png)

**Dashboard after cancel — status shows CANCELLED in red**
![UI Cancelled](TEST_EVIDENCE/ui/ui_cancelled.png)

---

### Queue UI

**Today's queue page — staff view**
![UI Queue](TEST_EVIDENCE/ui/ui_queue.png)

---

## 6. Bugs Found

### Bug 1 — Spring Security returns 403 instead of 401 for unauthenticated requests
**Severity:** Medium
**Description:** When accessing a protected endpoint with no token, Spring Security's default behaviour returns 403 Forbidden instead of the semantically correct 401 Unauthorized.
**Reproduced:** GET /api/appointments with no Authorization header → 403 instead of 401
**Fix applied:** Added a custom `AuthenticationEntryPoint` in `SecurityConfig.java` to return 401 with a JSON body.
**Status:** Fixed

### Bug 2 — Queue number resets to 1 for each date independently
**Severity:** Low / Expected behaviour
**Description:** Queue numbers are assigned per date, not globally. Two appointments on different dates can both be #1. This is intentional design but could confuse users who expect a global queue number.
**Status:** Known, by design. Would add date context to queue display in a future iteration.

### Bug 3 — Cancelled appointment still shows in queue page
**Severity:** Medium
**Description:** The queue endpoint returns all appointments for today ordered by queue number, including CANCELLED ones. A cancelled appointment should not appear in the active queue.
**Reproduced:** Create appointment → cancel it → GET /api/appointments/queue/today → cancelled appointment still appears
**Fix:** The `findByAppointmentDateOrderByQueueNumber` query should filter out CANCELLED status. Would update to `findByAppointmentDateAndStatusNotOrderByQueueNumber(LocalDate.now(), AppointmentStatus.CANCELLED)`.
**Status:** Known bug, not fixed in this submission — documented honestly as required.

---

## 7. What You Would Improve

**Testing**
- Add contract tests between frontend and backend using Pact or similar
- Add load/stress tests for the queue endpoint to verify behaviour under concurrent bookings
- Add more granular role tests — currently ADMIN role is registered but behaves identically to STAFF, which should be tested explicitly
- Add test coverage reporting with Istanbul/nyc for the API tests

**Application**
- Fix Bug 3 — filter cancelled appointments from the queue endpoint
- Add input validation using Jakarta Bean Validation (`@NotNull`, `@NotBlank`) on DTOs instead of manual if-checks in the service layer
- Add pagination to the GET all appointments endpoint — unbounded lists are a production risk
- Add appointment date uniqueness enforcement at the database level as a constraint, not just in application code
- Add refresh token support — current JWT expires after 24 hours with no way to renew without re-login
- Add an audit trail — timestamps for created/updated/cancelled events on appointments

**Infrastructure**
- Add a Docker Compose file so the entire stack (PostgreSQL + backend + frontend) can be started with a single command
- Add GitHub Actions CI pipeline to run the API and UI tests automatically on every push
