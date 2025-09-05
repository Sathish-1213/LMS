# Library Management Microservices (Spring Boot 3, Security, JWT, MongoDB, Gateway)

**Stack**: Java 17, Spring Boot 3.3, Spring Cloud 2023, Spring Security, JWT, Spring Cloud Gateway, Eureka Discovery, MongoDB (NoSQL), Bean Validation (Jakarta), Docker Compose.

**Modules**
- `discovery-service` – Eureka registry
- `gateway-service` – Spring Cloud Gateway (routes to services, forwards JWT)
- `auth-service` – Register/Login, BCrypt hashing, JWT issuing/validation (MongoDB)
- `book-service` – Books CRUD with MongoDB, secured with JWT, Bean Validation
- `loan-service` – Loans management with MongoDB, secured with JWT, Bean Validation
- `common-libs` – Shared JWT utilities

## Quick Start (Dev)
1. Ensure Java 17 + Maven + Docker are installed.
2. Build all modules:
   ```bash
   mvn -q -DskipTests package
   ```
3. Start infra + services via Docker (first time builds images):
   ```bash
   docker compose up --build
   ```
4. Open Eureka: http://localhost:8761
5. Gateway entrypoint: http://localhost:8080

## Services (default ports)
- Gateway: `8080`
- Discovery (Eureka): `8761`
- Auth: `8081`
- Book: `8082`
- Loan: `8083`
- MongoDB: `27017`

## Auth Flow
- Register: `POST /auth/register` (auth-service)
- Login: `POST /auth/login` → returns JWT
- Use JWT as `Authorization: Bearer <token>` on requests to book/loan services (through gateway).

## Example Routes via Gateway
- `POST http://localhost:8080/auth/auth/register`
- `POST http://localhost:8080/auth/auth/login`
- `POST http://localhost:8080/books/api/books`
- `GET  http://localhost:8080/books/api/books`
- `POST http://localhost:8080/loans/api/loans`

**Default profiles** use `localhost` MongoDB. `docker` profile uses container hostnames.

**Note**: This is a starter template. Extend with domain rules (availability checks, cross-service calls, etc.).
