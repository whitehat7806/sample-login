# Spring Boot Login API

## 📖 About This Project

This is a session-based REST API built with **Java** and **Spring Boot**. It's a backend
authentication system that lets users register, log in, view their profile, change their
password, and log out.

It uses an in-memory **H2 Database** for quick setup and testing, and is built with **Maven**.
It demonstrates DTOs, request validation, custom exception handling, a standardized JSON
response envelope, and server-side session management via Spring's `HttpSession`.

## ⚙️ Core Technologies

- **Java 17+**
- **Spring Boot** (Spring Web, Spring Data JPA, Spring Validation)
- **Database:** H2 (in-memory)
- **Build Tool:** Maven
- **Lombok:** boilerplate reduction

---

## 🚀 Functionalities

### 1. User Registration
- Requires first name, a valid email, and a password of at least 6 characters. Last name is optional.
- Rejects duplicate emails with a `UserAlreadyExistsException`.

### 2. User Login
- Verifies email + password against the stored record.
- On success, creates an `HttpSession`, stores the user id server-side, and returns a `JSESSIONID` cookie.

### 3. Get Profile (protected)
- Reads the `JSESSIONID` cookie. Missing/invalid session → `401 Unauthorized`.
- Password is never serialized in responses (`@JsonIgnore`).

### 4. Change Password (protected)
- Requires the old password to match before applying the new one.
- New password must meet the same minimum length rule.

### 5. Logout
- Calls `session.invalidate()`, making the client's `JSESSIONID` useless going forward.

---

## 📡 API Endpoints

| Method | Endpoint                     | Description                        | Auth Required? |
|--------|-------------------------------|-------------------------------------|-----------------|
| POST   | `/api/auth/register`          | Register a new user                 | No              |
| POST   | `/api/auth/login`              | Log in, receive session cookie      | No              |
| GET    | `/api/auth/profile`            | Get the logged-in user's profile    | Yes             |
| POST   | `/api/auth/change-password`    | Change the user's password          | Yes             |
| POST   | `/api/auth/logout`             | Invalidate the current session      | Yes             |

All endpoints return: `{ "success": boolean, "message": string, "data": object }`

---

## 🧪 Testing with Postman

A ready-made `postman_collection.json` is included, with both happy-path and negative
scenarios (duplicate email, wrong password, unauthorized access).

1. Import `postman_collection.json` into Postman.
2. Run **Register**, then **Login** (Postman stores the `JSESSIONID` cookie automatically).
3. Run **Get Profile** / **Change Password** — the saved cookie authenticates these.
4. Run **Logout** to end the session.

To test the "unauthorized" negative cases, clear the `JSESSIONID` cookie in Postman
(via the "Cookies" link below the Send button) before retrying a protected request.

---

## 🛠️ Run Locally

```bash
mvn spring-boot:run
```

The app starts on `http://localhost:8080`. The H2 console is available at
`http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:logindb`, user: `sa`, no password).

## 🔒 Note

Passwords are stored as plain text in this version to keep the training example simple and
easy to inspect end-to-end. For a real deployment, hash passwords with BCrypt (e.g. via
Spring Security's `PasswordEncoder`) before persisting them.
