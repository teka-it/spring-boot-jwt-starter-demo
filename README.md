# Spring Boot JWT Starter Kit — Public Demo

![Spring Boot JWT Starter Kit](assets/cover.png)

A public showcase of the **Spring Boot JWT Starter Kit**: a production-oriented backend foundation built with Java 21, Spring Boot 4, PostgreSQL and Spring Security.

> This repository contains documentation, architecture details and API examples. The complete source code is available in the paid starter kit.

[Get the complete starter kit](https://tekait.gumroad.com/l/spring-boot-jwt-starter)

## What the full starter includes

- Java 21 and Spring Boot 4
- Spring Security
- JWT access tokens
- Secure refresh-token rotation
- Registration and login
- `USER` and `ADMIN` roles
- BCrypt password hashing
- SHA-256 hashed refresh tokens
- PostgreSQL and Flyway migrations
- Docker Compose
- Swagger/OpenAPI
- Centralized exception handling
- Integration tests with Testcontainers
- Detailed documentation

## Authentication flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database

    Client->>API: POST /api/auth/login
    API->>Database: Verify user and password
    Database-->>API: User and roles
    API->>Database: Store refresh-token hash
    API-->>Client: Access token + refresh token

    Client->>API: GET /api/users/me\nBearer access token
    API-->>Client: Current user

    Client->>API: POST /api/auth/refresh
    API->>Database: Validate token hash
    API->>Database: Revoke old token and store new hash
    API-->>Client: New token pair

    Client->>API: POST /api/auth/logout
    API->>Database: Revoke refresh token
    API-->>Client: 204 No Content
```

## API overview

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| `GET` | `/api/health` | Health check | Public |
| `POST` | `/api/auth/register` | Register a user | Public |
| `POST` | `/api/auth/login` | Log in | Public |
| `POST` | `/api/auth/refresh` | Rotate tokens | Refresh token |
| `POST` | `/api/auth/logout` | Revoke refresh token | Refresh token |
| `GET` | `/api/users/me` | Get current user | Bearer token |

See [the example requests](examples/api-requests.http).

## Project structure in the full version

```text
src/main/java/nl/javalaunch/starter
├── auth
│   ├── controller
│   ├── dto
│   └── service
├── user
│   ├── controller
│   ├── dto
│   ├── entity
│   └── repository
├── role
├── refreshtoken
├── security
├── config
└── common
    └── exception
```

## Security choices

- Access tokens are short-lived and are not stored in the database.
- Refresh tokens are cryptographically random and stored only as SHA-256 hashes.
- Refresh tokens are rotated after use.
- Passwords are hashed with BCrypt.
- Configuration is supplied through environment variables.
- Integration tests run against a real temporary PostgreSQL database.

Read more in [Security notes](docs/security-notes.md) and [Architecture](docs/architecture.md).

## Who it is for

- Developers learning Spring Boot authentication
- Experienced developers who want to skip repetitive setup
- Freelancers starting client projects
- Small teams looking for a consistent backend foundation

## Full version

The complete product includes all source code, migrations, Docker configuration, Swagger documentation, automated tests and setup guides.

**Introductory price: €19**

[Get the complete Spring Boot JWT Starter Kit](https://tekait.gumroad.com/l/spring-boot-jwt-starter)

## Feedback

Questions or suggestions are welcome through GitHub Issues. Please do not use this public repository for customer support involving purchased source code or private project details.

## License

The documentation and assets in this demo repository may be viewed and shared with attribution. The paid starter kit uses a separate commercial license and may not be redistributed or resold.
