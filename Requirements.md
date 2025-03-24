## Introduction
In this project, we follow the principles of Clean Architecture, which separates concerns into well-defined layers.
This modular design makes our system easier to maintain, extend, and test.
Well-written tests are essential to ensure stability when introducing new features or refactoring code, detect bugs early and ensure that each layer behaves correctly on its own and as part of the full system.

## General
To run and write backend tests, make sure the following are in place:

- Go environment set up (Go version as defined in the `go.mod` file)
- Use of `testify/assert` for expressive assertions
- Use of test suite helpers for setup/cleanup where applicable

## Storage Layer

- **Requires Docker**:
  - Uses a real PostgreSQL database
  - Docker container provides the DB instance
- DB is reset and seeded using helpers:
  - `suite.ResetDB()`
  - `suite.InsertSeed(...)`
- Covers full DB interactions: inserts, queries, transactions

## Service Layer

- **No Docker required**
- Tests use **mocked repositories** (via `/storage/_mock`)
- Focuses on **business logic** and internal function behavior
- Fast and isolated Unit Tests
- Useful for testing error propagation and branching logic

## Server Layer

- **No Docker required**
- Tests cover:
  - Middleware behavior
  - HTTP routing and handlers
  - Query param parsing
  - Validation logic
  - Response status codes and body
- You **should use [Fiber's test utilities](https://docs.gofiber.io/api/fiber)** for consistency and clarity:  
  ```app := fiber.New()```