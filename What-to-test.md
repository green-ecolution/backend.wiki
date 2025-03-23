> **Anmerkung:** Wäre gut, wenn du erwähnst, in welchen Layern wir typischerweise Tests schreiben: Service Layer → Logik testen , Server/Handler Layer → HTTP-Endpunkte testen, Repository Layer → DB-Zugriffe testen

> **Anmerkung:** Es sieht so aus, als würdest du dich nur auf die Repository-Tests konzentrieren. Was ist mit der Server-Schicht und der Service-Schicht?
Dort braucht man meistens keinen direkten Kontakt zur Datenbank, sondern wir arbeiten mit Demo-Testdaten oder Mocking/Stubbing.


In general, we aim to cover both positive (happy path) and negative (error cases) scenarios.

Key areas to test:
- Repository methods: CRUD operations for entities like TreeCluster, including:
     - creation with different sets of data (minimal vs full)
     - error handling (invalid inputs, canceled context, internal errors)
     - data relationships (e.g. linking trees to clusters)
- Database behavior:
     - Correct seeding
     - Transaction rollback
- Business logic: if there's any logic in the repository methods, that should be tested.
- Edge cases: e.g. missing required fields, context cancellation, invalid foreign keys.