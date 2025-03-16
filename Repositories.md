## 1. Introduction
The repository layer acts as a bridge between the business logic (`service`) and the database (`storage`). It allows clean access to the database by organizing SQL queries and providing a structured API.  
In this project, we use **sqlc** to manage SQL queries and automatically generate Go code. This makes database access easier and ensures type safety.  

> **Anmerkung:** Repository ist mehr als nur die Schnittstelle zur Datenbank. Neben der Datenbank haben wir noch Repositories für das Routing mit Valhalla, Vroom und ORS, das Auth Repository für die Schnittstelle zu Keycloak und das S3 Repo für die S3 anbindung. Du beschreibst hier und auf der gesamten Seite nur die Datenbank und sqlc.

## 2. Repository layer  
The entire repository layer is located in the `internal/storage` directory. Inside this directory, there are different repository packages, each representing a specific entity in the database. For example, there are separate repositories for **Tree**, **Vehicle**, **Region**, **Sensor**, and others.  
~Each repository is divided into different files, where each file handles a specific function. The `tree` repository, for example, has files like `get.go`, `create.go`, and `update.go`. These files handle different CRUD operations (Create, Read, Update, Delete) for trees.~  

The following diagram shows the storage layer in the project architecture:  

```
.
├── config         # Configuration files
├── internal
│   ├── entities  # Domain models (data structures)
│   ├── server    # Server setup (HTTP, gRPC, etc.)
│   ├── service   # Business logic
│   ├── storage   # Database and repository layer
│   │   ├── storage.go # Interfaces and repository definitions
│   │   ├── postgres
│   │   │   ├── _sqlc      # Automatically generated SQLC code
│   │   │   ├── queries    # SQL query files
│   │   │   ├── tree       # Repository for "Tree"
│   │   │   │   ├── create.go
│   │   │   │   ├── get.go
│   │   │   │   ├── update.go
│   │   │   │   ├── trees.go
|   |   ├── ... # other repo implementations
└── main.go
```

A key element in this structure is the **`storage.go`** file. This file defines repository interfaces, which act as contracts that concrete implementations must follow. Below is an example of the `TreeRepository` interface:  

```go
type TreeRepository interface {
    GetAll(ctx context.Context, query *entities.TreeQuery) ([]*entities.Tree, int64, error)
    GetByID(ctx context.Context, id int32) (*entities.Tree, error)
    Create(ctx context.Context, fn func(tree *entities.Tree, repo TreeRepository) (bool, error)) (*entities.Tree, error)
    Update(ctx context.Context, id int32, updateFn func(tree *entities.Tree, repo TreeRepository) (bool, error)) (*entities.Tree, error)
    Delete(ctx context.Context, id int32) error
}
```
This definition ensures that every `TreeRepository` has methods to fetch all trees, fetch a tree by its ID, create a tree, update a tree, and delete a tree.

> **Anmerkung:** Das ist falsch. Ja die implementierung der repos liegt in `internal/storage` aber für die Postgres Datenbank zusätzlich in `postgres`. Der Satz `each representing a specific entity in the database` ist auch verkehrt! Auch hier ist der Titel von diesen Kapitel irreführend, es gibt mehr repos als nur zur datenbank. 

## 3. Communication between Repository and PostgreSQL  
Repositories communicate with the PostgreSQL database by executing SQL queries. These queries are not written directly in Go code but are placed in separate `.sql` files. This makes it easier to manage database logic separately from application logic.  
Inside the **`queries`** directory, SQL queries for different entities are stored.

![image](https://github.com/user-attachments/assets/66bb30eb-5a39-4a95-8054-e72b555eb6f9)

For example, the `trees.sql` file contains queries for the `Tree` entity, including the following:

```sql
-- name: GetTreeByID :one
SELECT * FROM trees WHERE id = $1;
```

This SQL query has the tag `-- name: GetTreeByID :one`, which means it returns exactly one row from the `trees` table. sqlc uses this metadata to automatically generate a corresponding Go function.

## 4. How SQLC Works  
`sqlc` is a tool that reads `.sql` files and generates type-safe Go functions. This reduces the need to manually write SQL queries in Go and avoids mistakes caused by wrongly formatted queries or unsafe SQL constructions.  

The typical workflow with sqlc in this project is as follows:

1. The developer writes SQL queries in a `.sql` file.
2. sqlc is executed with the command `make generate`.
3. sqlc reads the SQL file and generates a `.sql.go` file containing Go functions to run the queries.

![image](https://github.com/user-attachments/assets/2fd2d1fa-91b3-443a-b353-80dd1a501cd3)


For the `GetTreeByID` query shown earlier, sqlc generates the following Go function inside `trees.sql.go`:

```go
func (q *Queries) GetTreeByID(ctx context.Context, id int32) (*Tree, error) {
    row := q.db.QueryRow(ctx, getTreeByID, id)
    var i Tree
    err := row.Scan(
        &i.ID,
        &i.CreatedAt,
        &i.UpdatedAt,
        &i.TreeClusterID,
        &i.SensorID,
        &i.PlantingYear,
        &i.Species,
        &i.Number,
        &i.Latitude,
        &i.Longitude,
        &i.WateringStatus,
        &i.Geometry,
        &i.Description,
        &i.Provider,
        &i.AdditionalInformations,
        &i.LastWatered,
    )
    return &i, err
}
```
This function can be used directly in the repository methods to retrieve a Tree entity from the database.  

## 5. Example: The GetByID Function in TreeRepository  
After sqlc has generated the `GetTreeByID` function, it can be used in the repository layer. The `GetByID` method in `get.go` uses exactly this generated function:

```go
func (r *TreeRepository) GetByID(ctx context.Context, id int32) (*entities.Tree, error) {
    log := logger.GetLogger(ctx)
    row, err := r.store.GetTreeByID(ctx, id)
    if err != nil {
        log.Debug("failed to get tree by id in db", "error", err, "tree_id", id)
        return nil, r.store.MapError(err, sqlc.Tree{})
    }

    t, err := r.mapper.FromSql(row)
    if err != nil {
        log.Debug("failed to convert entity", "error", err)
        return nil, err
    }

    if err := r.mapFields(ctx, t); err != nil {
        return nil, err
    }

    return t, nil
}
```

Here is what happens:
1. The method `GetByID` is called and receives an `id` identifying the tree.
2. The generated sqlc function `GetTreeByID` is called to fetch tree data from the database.
3. Data mapping: SQL data is converted into a Go struct (`entities.Tree`) using `r.mapper.FromSql(row)`.
4. The final `Tree` object is returned so it can be used further in the service layer.


> **Anmerkung:** Ich finde diese Wiki Seite beschreibt nicht das, was es aussagen sollte. Wie bereits beschrieben sollte dieses Kapitel meiner Meinung nach mehr um die allgemein verwendeten Repositories gehen, nicht wie diese implementiert sind. Natürlich macht es sinn auch ein bisschen auf die Implementierung zu gehen, dann aber in einem extra Kapitel oder sogar eine eigene Seite. Und dann nicht nur auf die Datenbank sondern auch die anderen Repos. Entweder Teil wir das auf oder die Repos werden mit bei den jeweiligen Seiten (S3, Vroom, ...) beschrieben, dann macht der Titel von dieser Seite aber keinen Sinn. Vielleicht kann man auch auf diese Seite https://pkg.go.dev/github.com/green-ecolution/green-ecolution-backend/internal/storage verweisen wo ja alle notwendigen Repos und deren Funktion aufgeführt sind