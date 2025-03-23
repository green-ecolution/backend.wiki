> **Anmerkung:** Einleitung fehlt noch ein bisschen: Vielleicht kannst du kurz erklären, warum Tests wichtig sind, gerade in unserer **Clean Architecture**.

> **Anmerkung:** Vielleicht kurz erwähnen, wo man die genaue Go-Version findet (z. B. in der go.mod),

> **Anmerkung:** Wäre gut, wenn du erwähnst, in welchen Layern wir typischerweise Tests schreiben: Service Layer → Logik testen , Server/Handler Layer → HTTP-Endpunkte testen, Repository Layer → DB-Zugriffe testen

> **Anmerkung:**  backend läuft in einem Container?

> **Anmerkung:** _Some test helpers (like ResetDB or InsertSeed) require the database to be reachable and in a clean state._ ==> ich glaube nur die Repo tests benötigen Zugriff auf Database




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