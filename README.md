# authentification-jwt

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)]  
[![Java](https://img.shields.io/badge/java-17%2B-blue)]  
[![Spring Boot](https://img.shields.io/badge/spring--boot-3.x-green)]

---

Executive summary

This repository contains a compact, production-informed reference implementation of stateless JWT authentication using Spring Boot and Spring Security. It demonstrates a complete authentication flow: credentials validation, JWT issuance, and request authorization through a security filter that validates bearer tokens.

The code is intentionally small and clear to serve as a learning aid or as a starting point for integration into a real application.

Table of contents

- Overview
- Architecture & core components
- Running the project
- Configuration
- Authentication and authorization flow
- API reference (endpoints & examples)
- Security considerations
- Extending & production hardening
- Testing
- Troubleshooting
- License

Overview

- Frameworks: Spring Boot, Spring Security
- Token library: JJWT (io.jsonwebtoken)
- User store: In-memory (InMemoryUserDetailsManager) for demo/testing
- Goals: Simple, secure-by-design defaults, clear separation of concerns

Architecture & core components

- JwtService
  - Responsible for generating and validating JWTs (claims, subject, expiry) using an HMAC secret.
- MyUserDetailsService
  - Provides user details for authentication. Currently wraps an InMemoryUserDetailsManager with two sample users.
- JwtAuthFilter (OncePerRequestFilter)
  - Intercepts requests, extracts Bearer token from Authorization header, validates it and populates SecurityContext.
- SecurityConfig
  - Configures HTTP security, disables CSRF for APIs, allows unauthenticated access to /api/auth/**, registers JwtAuthFilter before UsernamePasswordAuthenticationFilter.
- AuthController
  - /api/auth/login endpoint for exchanging credentials for a JWT
  - Example protected endpoint /api/hello for validating authenticated access

Project structure (key files)

- src/main/java/org/example/authentificationjwt/
  - AuthentificationJwtApplication.java (application entrypoint)
  - config/SecurityConfig.java
  - controller/AuthController.java
  - filter/JwtAuthFilter.java
  - model/AuthRequest.java, AuthResponse.java
  - service/JwtService.java, MyUserDetailsService.java
- src/main/resources/application.properties

Running the project

Prerequisites
- Java 17 or later
- Maven 3.6+
- Optional: Docker (for containerized deployment)

Build and run

1. Build the application:
   mvn clean package

2. Run using Spring Boot Maven plugin:
   mvn spring-boot:run

By default the server listens on the port set in src/main/resources/application.properties (commonly 8088 in this project). Adjust as needed.

Configuration

Important properties (src/main/resources/application.properties):
- app.jwt.secret — secret used to sign tokens (HMAC). Use a securely generated 256-bit (32-byte) secret or longer.
  Example generation (OpenSSL):
  openssl rand -base64 32
- app.jwt.expiration-ms — token lifetime in milliseconds (e.g. 3600000 = 1 hour)

Do not commit secrets to source control. Use environment variables, a secrets manager, or Spring Cloud Config for production.

Authentication and authorization flow

1. Client POSTS credentials to /api/auth/login with JSON: { "username": "...", "password": "..." }.
2. Spring Security authenticates credentials via AuthenticationManager (backed here by MyUserDetailsService).
3. On successful authentication, JwtService generates a compact JWT with subject and claims (roles), signed with the configured secret.
4. Client attaches the token in subsequent requests as a Bearer token in the Authorization header:
   Authorization: Bearer <token>
5. JwtAuthFilter validates the token and, if valid, sets an authenticated principal into the SecurityContext allowing access to protected endpoints.

API reference

1) POST /api/auth/login
- Purpose: Authenticate a user and return a JWT.
- Request JSON:
  {
    "username": "user",
    "password": "password"
  }
- Response JSON (200 OK):
  {
    "token": "<JWT>"
  }

2) GET /api/hello
- Purpose: Example protected endpoint. Requires Authorization header.
- Response JSON (200 OK):
  {
    "message": "Bonjour, endpoint protégé OK"
  }

Examples (curl)

- Login
  curl -X POST http://localhost:8088/api/auth/login \
       -H "Content-Type: application/json" \
       -d '{"username":"user","password":"password"}'

- Call protected endpoint
  curl http://localhost:8088/api/hello \
       -H "Authorization: Bearer <PASTE_TOKEN_HERE>"

Default demo users
- user / password — ROLE_USER
- admin / admin123 — ROLE_ADMIN

Security considerations & production hardening

This demo favors clarity over production-grade defaults. If you plan to use the code as a base for production, apply the following hardening steps:

- Secrets and keys
  - Never store the JWT secret in plaintext within the repository. Use environment variables, HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, etc.
  - Consider asymmetric signing (RS256) when you have multiple services verifying tokens; private key stays on issuer, public key is distributed to verifiers.

- Password storage
  - Replace {noop} plaintext passwords with a PasswordEncoder (BCryptPasswordEncoder is recommended).
  - Persist users and passwords in a secure datastore (database, LDAP) rather than in-memory.

- Token design
  - Keep the token payload minimal: subject, issuedAt, expiration, and only essential claims.
  - Avoid storing sensitive data in JWT claims.
  - Use short token lifetimes and implement refresh tokens if needed.

- Revocation
  - JWTs are stateless; to revoke tokens early, implement a blacklist or track token identifiers (jti) with a datastore.

- HTTPS
  - Always serve APIs over TLS to protect tokens in transit.

Extending the sample

- Replace MyUserDetailsService with a repository-backed UserDetailsService.
- Add a PasswordEncoder bean and replace stored passwords with BCrypt hashes.
- Implement refresh tokens and a /api/auth/refresh endpoint.
- Switch to RS256: generate an RSA keypair and sign with the private key while distributing the public key to verifiers.

Testing

- Unit tests: cover JwtService (generation, validation, expiry handling) and JwtAuthFilter behavior.
- Integration tests: boot the application and run end-to-end scenarios against /api/auth/login and protected endpoints.

Troubleshooting

- InvalidSignatureException / MalformedJwtException: verify that the same secret is used for signing and verifying and that the token was not tampered with.
- Authentication failures on login: check user credentials and the configured PasswordEncoder.
- Token expired: ensure the system clocks of issuer and verifier are accurate; check app.jwt.expiration-ms.

Style and maintenance notes

- The code aims to be compact and readable. Keep security-related code in small, well-tested components (JwtService, filter, user service).
- Add comprehensive tests when adding features (refresh tokens, revocation, persistent user store).

License

This project is provided as sample/demo code. Add an explicit license file (e.g. MIT) before publishing or reusing in other projects.

Acknowledgements

- JJWT (io.jsonwebtoken) for token handling
- Spring Security for authentication plumbing

Change log

- Initial demo implementation: stateless JWT authentication with in-memory users and request filter.
