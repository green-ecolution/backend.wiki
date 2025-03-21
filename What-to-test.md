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