# Requirements
To run and write backend tests, make sure the following are in place:

- Go environment set up (Go version as defined in the project).
- Docker is running:
    - The backend and the database run in containers.
    - Tests rely on a working database connection, which is provided via Docker.
    - Some test helpers (like ResetDB or InsertSeed) require the database to be reachable and in a clean state.
- Test database available and configured (usually started via Docker Compose)
- Use of testify/assert for assertions.
- Use of the provided test suite helpers:
    - suite.ResetDB() – resets the database to a clean state
    - suite.InsertSeed(...) – loads predefined test data
- Each test should be isolated: avoid side effects and clean up after execution (handled via ResetDB).