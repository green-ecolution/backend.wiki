The repository layer in our system serves as a bridge between the business logic and various external services. It is responsible for managing data access and interactions with different storage and processing components. The repository layer consists of several key components:

| Repository              | Purpose                                      | Location            |
|-------------------------|----------------------------------------------|---------------------|
| **Database Repositories** | Manage PostgreSQL access via sqlc         | `storage/postgres/` |
| **Routing Repositories**  | Handle route planning via Valhalla, Vroom, ORS | `storage/routing/`  |
| **Auth Repository**       | Connects to Keycloak for authentication     | `storage/auth/`     |
| **S3 Repository**        | Manages interactions with AWS S3            | `storage/s3/`       |

### Overview of Directory Structure:

```
├── config         # Configuration files
├── internal
│   ├── entities  # Domain models (data structures)
│   ├── server    # Server setup (HTTP, gRPC, etc.)
│   ├── service   # Business logic
│   ├── storage   # Repository layer
│   │   ├── storage.go  # Interfaces and repository definitions
│   │   ├── postgres    # Database repositories
│   │   ├── routing     # Routing repositories (Valhalla, Vroom, ORS)
│   │   ├── auth        # Authentication repository (Keycloak)
│   │   ├── s3          # Object storage (S3)
│   ├── ...
└── main.go
```

For more details on specific repository implementations, refer to the [Go Documentation - Internal Storage](https://pkg.go.dev/github.com/green-ecolution/green-ecolution-backend/internal/storage).

## Database Repositories

Our system uses `sqlc` to manage SQL queries and automatically generate Go code, simplifying database interactions and ensuring type safety. The database repositories are located in `internal/storage/postgres/`, with separate repository packages representing different database entities such as **Tree, TreeCluster, Vehicle, Region,** and **Sensor**.

Rather than writing SQL queries directly in Go code, queries are stored in `.sql` files within the `queries` directory. This separation keeps database logic organized and manageable. For example, the `trees.sql` file contains queries for interacting with the **Tree** entity, such as:

```sql
-- name: GetTreeByID :one
SELECT * FROM trees WHERE id = $1;
```

This query includes a `-- name:` tag, which `sqlc` uses to generate a corresponding Go function. `sqlc` reads SQL files and creates type-safe Go functions, reducing the need for manual SQL writing and preventing common query-related errors. 

This approach improves **maintainability** by keeping database queries separate from business logic.


## Routing Repositories


## Authentication Repository

The authentication repository manages user authentication, token validation, and access control using **Keycloak**, an identity and access management system. This repository is responsible for:

- Validating **OAuth2** tokens.
- Ensuring **role-based access control (RBAC)**.
- Handling **user session management**.

### Authentication Process

1. **User Login:**  
   - The authentication repository interacts with **Keycloak** to verify the provided credentials.
   - If successful, **Keycloak** issues an **access token**.

2. **Token Validation:**  
   - Before granting access to **protected resources**, the repository verifies the access token.
   - Ensures the user has the correct **permissions** based on assigned roles.

## Object Storage Repository

The **S3 repository** is responsible for managing object storage operations using **AWS S3**. It handles **file uploads, retrievals,** and **secure access management**. The repository abstracts direct interactions with **S3**, providing a structured API for file handling operations.

### The S3 repository supports:

- **Uploading and retrieving files** with defined storage buckets.
- **Generating presigned URLs** to enable secure file access without exposing direct bucket permissions.
- **Managing bucket policies and lifecycle rules** to optimize storage costs and retention strategies.
