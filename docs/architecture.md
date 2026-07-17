# Architecture

The full starter uses a feature-oriented package structure. Authentication, users, roles, refresh tokens and shared infrastructure are separated so that each area can evolve independently without introducing unnecessary architectural complexity.

## Main components

- **Auth controllers** expose registration, login, refresh and logout endpoints.
- **Authentication services** coordinate credential validation and token issuance.
- **JWT services** create and validate short-lived access tokens.
- **Refresh-token services** generate random tokens, store only their hashes and enforce rotation.
- **User and role repositories** persist identities and authorization roles.
- **Flyway** manages the database schema.
- **Spring Security** protects endpoints without server-side HTTP sessions.

## Data flow

```mermaid
flowchart LR
    C[Client] --> A[Spring Boot API]
    A --> S[Spring Security]
    S --> J[JWT validation]
    A --> P[(PostgreSQL)]
    P --> U[Users and roles]
    P --> R[Refresh-token hashes]
```

The implementation intentionally avoids unnecessary microservices or framework abstractions. It is designed to be understandable, extensible and suitable as the foundation of a larger application.
