# 🔐 Security & Authentication

To ensure only authorized users can access critical rover features (like robotic arm control), a secure authentication system is implemented using Azure SQL.

---

## 👥 User Access Control

* Only registered users (developers, researchers) can control the robotic arm.
* Manual rover movement and sensor reading may remain open or semi-restricted depending on future expansion.

---

## 🗄️ Azure SQL Integration

### Database Structure:

\| Table: `users` |
\|--------|--------|
\| `id` (int) | Primary Key |
\| `username` (varchar) | Unique login |
\| `password_hash` (varchar) | Encrypted password |
\| `role` (varchar) | e.g. `admin`, `operator` |

---

## 🔐 Authentication Flow

```mermaid
sequenceDiagram
    participant GUI
    participant Backend
    participant DB

    GUI->>Backend: Send login (username/password)
    Backend->>DB: Query user credentials
    DB-->>Backend: Return match/no match
    Backend-->>GUI: Auth success/failure
```

* Passwords are stored hashed (SHA-256 or bcrypt)
* Backend verifies credentials via JDBC

---

## 🧩 Spring Boot Configuration

```properties
spring.datasource.url=jdbc:sqlserver://<your-db>.database.windows.net:1433;database=roverdb
spring.datasource.username=YOUR_USER
spring.datasource.password=YOUR_PASSWORD
```

> Use environment variables or encrypted config for deployment.

---

## 🛡️ Security Measures

* Limited rate of login attempts
* Logging of suspicious access
* Role-based API access filtering (future)
* Use HTTPS for deployment

---

Authentication ensures that only trusted individuals can trigger high-risk operations in the rover system.
