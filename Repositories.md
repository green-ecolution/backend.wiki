The **repository layer** in our system serves as a bridge between the **business logic** and **various external services**. It is responsible for managing data access and interactions with different storage and processing components. The repository layer consists of several key components:

| Repository              | Purpose                                      | 
|-------------------------|----------------------------------------------|
| **Database Repositories** | Manage database access          | 
| **Routing Repositories**  | Handle route optimizing and planning  | 
| **Auth Repository**       | Connects to OIDC Provider for authentication     |
| **S3 Repository**        | Manages interactions with S3 Buckets            | 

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
│   │   ├── routing     # Routing repositories
│   │   ├── auth        # Authentication repository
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

> **Anmerkung:** Vielleicht sollten wird noch erwähnen, warum wir sqlc nutzen und kein ORM

> **Anmerkung:** Ich würde hier auch nicht zu detailiert in die verwendung von sqlc eingehen sondern eher auf die offiziele doku verwiesen

## Routing Repositories

We use **routing repositories** to plan the best routes for **watering trucks** in our smart tree watering system, **Green Ecolution**.

Routing repositories help **find the fastest routes, calculate distances, and optimize trips**. Instead of handling complicated routing logic manually, our system uses three **external routing services** to do the work:

> **Anmerkung:** Ich würde diesen Satz "Instead of handling complicated routing logic manually" umschreiben oder begründen, warum wir auf externe routing services setzten, der Satz alleine klickt ein bisschen traurig.

### OpenRouteService (ORS) 
 - ORS plans routes based on different transport types, such as **cars, bikes, or walking**. It also considers **road restrictions**, ensuring that watering trucks follow **suitable routes**.

 - Example: **avoiding low bridges and restricted roads** when planning watering routes.

### Valhalla  
  - Valhalla dynamically **adjusts routes based on live traffic conditions**. If a road is blocked or congested, the system finds a better route in real-time. It can also estimate **how far a truck can travel within a set time**.

 - Example: **checking which trees can be reached within 15 minutes**, helping to plan **efficient watering schedules**.

### VROOM  
 - VROOM optimizes **multi-vehicle and multi-stop routes**, ensuring that watering trucks **cover all assigned trees with minimal travel distance**. It assigns jobs to the **nearest available vehicle**, reducing **fuel consumption and time**.
 
 - Example: **assigning watering tasks to the closest truck**, making operations **faster and more efficient**.


By combining these routing services, **Green Ecolution** ensures that trees **receive water at the right time**, using the **best routes**, and with **minimal waste of resources**.  

> **Anmerkung**: Hier wúrde ich nicht weiter auf die einzelnen tatsächlichen implementierungen eingehen, das kann in den jeweiligen Kapitel die wir dazu haben passieren, aber das ist schon mal etwas an text, was einfach in die Kapitel verschoben werden kann :+1: 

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

The **S3 repository** is responsible for managing **object storage operations** using **AWS S3**. It handles file uploads, retrievals, and secure access management. The repository abstracts direct interactions with **S3** and provides a structured API for file handling operations.

### Functions of the S3 Repository:
- Uploading and retrieving files using defined storage buckets.
- Generating presigned URLs to enable **secure access** to files without exposing direct bucket permissions.

### Using S3 for GPX Routes in Our System: 
**GPX (GPS Exchange Format)** is an XML-based file format used for storing and exchanging GPS data. A **GPX file** contains geographic information such as waypoints, routes, and tracks, which can be used by GPS devices or mapping services.

In our system, GPX files are used for route planning of watering vehicles. These files contain the optimal route a vehicle should take to efficiently water specific trees. This information is based on **routing services** such as **Valhalla, VROOM, and ORS**.

To efficiently store and provide GPX routes, our system uses **AWS S3**. The **GPX files** are stored in a dedicated S3 bucket and can be retrieved dynamically when needed.

Once a GPX file is generated, it is made accessible via a **URL** and stored in the **watering plans**. This allows the watering vehicles to directly retrieve and follow their optimal routes.

### Benefits of Using S3 for GPX Files:  
- Stores a large number of GPX files without performance issues.  
- Provides file access at any time, independent of server load.  
- Controls file access via presigned URLs to prevent unauthorized access.  

> **Anmerkung:** das gleiche auch hier: Das sollte vielleicht in das S3 Kapitel



> **Generelle Anmerkung:** Mich irritieren die ganzen fett geschriebenen Teile im Satz, da werden Teile fett geschrieben, die keine große bedeutung haben, ich bin dafür diese zu entfernen und nur mit bedacht zu verwenden, also bei Wörtern, bei denen es wirklich sinn macht, diese zu betonen