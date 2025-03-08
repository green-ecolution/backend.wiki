The backend of this open-source project is built using [Go (Golang)](https://go.dev/), a statically typed, compiled language designed for efficiency, concurrency, and scalability. Go is well-suited for building robust backend services due to its lightweight goroutines, strong standard library, and easy deployment.

The architecture follows the Clean Architecture principle, ensuring separation of concerns and maintainability. It is structured into the following layers:

- **Handler Layer:** The HTTP handling is done using [Fiber](https://gofiber.io/), a high-performance web framework inspired by Express.js. Fiber provides an intuitive API, fast routing, and built-in middleware, making it an excellent choice for building RESTful APIs.
- **Service Layer:** Implements business logic and ensures data consistency. This layer abstracts the core functionalities and communicates with the storage layer.
- **Storage Layer:** Uses [sqlc](https://sqlc.dev/), a tool that generates type-safe Go code from SQL queries. This approach improves performance by eliminating runtime query parsing and ensures safety by leveraging compile-time checks.

For dependency management, the project uses Go Modules, ensuring reproducible builds and clear version control. Testing is facilitated using `testing`, `testify`, and `mock` implementations.

The backend is containerized with Docker, allowing easy deployment and scalability. Additionally, it integrates seamlessly with NixOS or QEMU for development and deployment automation.

Weiter auf Go Tools eingehen und welche Tools benötigt werden, wenn nicht 1.24 benutzt wird (oder diesen Part vielleicht in Requirements?)