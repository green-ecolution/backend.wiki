### 1. What is Swagger?
Swagger is an open-source framework used to design, document, and test RESTful APIs. It provides an interactive **Swagger UI** that allows developers to explore API endpoints, send test requests, and view responses without using external tools like Postman.

Swagger follows the **OpenAPI Specification (OAS)**, which standardizes API documentation. This makes it easier to share and understand API structures across teams.

In our backend, we use Swagger to automatically generate up-to-date, interactive API documentation based on our Go code. This helps both backend and frontend teams understand available endpoints, verify responses, and debug faster during development. Swagger also supports testing endpoints in real time and plays a key role in onboarding new developers.

For more details, visit: https://github.com/swaggo/swag


### 2. Swagger in Our Backend

In our system, Swagger is integrated using the [Swaggo](https://github.com/swaggo/swag) tool, which parses specially formatted comments in our Go code to generate an OpenAPI definition.

The Swagger UI is accessible at:
https://<domain>/api/v1/swagger

Example: https://app.dev.green-ecolution.de/api/v1/swagger

All configuration is automatically generated during build time, so the documentation always reflects the current state of the code.


### 3.  Overview of Available Endpoints
Our backend provides multiple REST endpoints grouped by functionality. Below is a short overview of the most relevant ones:

* **/info** – Returns metadata about the app and server
* **/cluster** – Manages tree clusters, their data and related operations 
* **/tree** – Provides access to individual tree data and related operations
* **/sensor** – Handles sensor data and related operations
* **/user** – Public and authenticated user-related operations (e.g. login)
* **/region** – Manages region-related operations 
* **/vehicle** – Manages vehicle-related operations
* **/watering-plan** – Manages watering plans, their dat and related operations
* **/evaluation** – Combines data from other repositories to return statistics of the data
* **/plugin** – Endpoint for managing plugins (with auth middleware)

These [endpoints](https://github.com/green-ecolution/green-ecolution-backend/blob/develop/internal/server/http/router.go) and others can be explored interactively through the Swagger UI.

### 4. How Are Routes and Models Documented?

We use Swaggo annotations directly in our Go code to define API routes, request/response types, and metadata.

To keep this documentation focused, we won’t go into detail here. For a complete guide on writing Swagger annotations, please refer to the official Swaggo documentation:

[Swaggo: Declarative Comments Format](https://github.com/swaggo/swag#declarative-comments-format)

If needed, examples of annotation usage can be found in the codebase (e.g., [GetAppInfo() route](https://github.com/green-ecolution/green-ecolution-backend/blob/develop/internal/server/http/handler/v1/info/handler.go)).

## 5. Swagger Authentication with Keycloak
Our system secures API access using **Keycloak**, an identity and access management solution. When accessing protected API endpoints in Swagger, users must first authenticate via **OAuth2 (accessCode flow)**.

#### Authentication Process:
1. Click the **"Authorize"** button in the Swagger UI.
2. Enter the required **client_id** and **client_secret**.
3. Swagger will request an **access token** from Keycloak.
4. The token is included in subsequent API requests for authentication.

Here’s an example of the Keycloak authentication popup in Swagger:

![Keycloak Authentication](https://github.com/user-attachments/assets/5fd9185e-f905-4981-9575-6fe38dc1b888)
