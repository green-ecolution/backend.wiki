> Anmerkung: Mir fehlt komplett ein Absatz dazu, welche Endpoints es bei uns im Backend gibt. Diese müssen ebenfalls nicht komplett ausführlich beschreiben werden, allerdings kurz genannt werden und welche Daten sie ausliefern.

## 1. What is Swagger?
Swagger is an open-source framework used to design, document, and test RESTful APIs. It provides an interactive **Swagger UI** that allows developers to explore API endpoints, send test requests, and view responses without using external tools like Postman.

Swagger follows the **OpenAPI Specification (OAS)**, which standardizes API documentation. This makes it easier to share and understand API structures across teams.

for more information please check the following link: https://github.com/swaggo/swag

> Anmerkung: Warum nutzen wir swagger? Wofür brauchen wir das in unserem System? Diese Info fehlt mir. Wir sollten uns auch möglichst knapp halten, da wir nicht die Dokumentation von Swagger nachahmen wollen, sondern nur sagen wollen, warum und wofür wir Swagger nutzen.

## 2. How Does Swagger Work?

Swagger works by reading special comments in the code (annotations) and generating a structured **OpenAPI definition**. This definition describes:
- Available API endpoints
- Request and response structures
- Authentication methods
- Possible error responses

Developers can then use the **Swagger UI** to interact with the API. By selecting an endpoint, they can send test requests and inspect the responses.

The Swagger UI for our system is available at:

`https://<url>/api/v1/swagger`, for example under: https://app.dev.green-ecolution.de/api/v1/swagger


## 3. Defining API Routes in Swagger

> Anmerkung: Ich glaube, das brauchen wir hier nicht zu erklären. Wir sollten einfach nur auf die Dokumentation von Swagger verweisen.

To document an API route in Swagger, we use annotations in our Go code. Here’s an example for the `/info` route:

```go
// @Summary     Get information about the app
// @Description Returns details about the app and server status
// @ID          get-app-info
// @Tags        Info
// @Produce     json
// @Success     200 {object} info.AppInfoResponse
// @Failure     400 {object} HTTPError
// @Failure     401 {object} HTTPError
// @Failure     403 {object} HTTPError
// @Failure     404 {object} HTTPError
// @Failure     500 {object} HTTPError
// @Router      /info [get]
func GetAppInfo(svc service.InfoService) fiber.Handler {
	// ...
}
```
### Available API Endpoints
- **`@Router /info [get]`**  
  - Defines the API route `/info` and specifies that it supports the **GET** method.
  - In the OpenAPI documentation, this will be listed under available endpoints.

### Request and Response Structures
- **`@Summary Get information about the app`**  
  - Provides a short title summarizing the purpose of the API.
- **`@Description Returns details about the app and server status`**  
  - Gives a more detailed explanation of what the API does.
- **`@Produce json`**  
  - Specifies that the API response will be in **JSON format**.
- **`@Success 200 {object} info.AppInfoResponse`**  
  - Indicates that a successful response (`HTTP 200 OK`) will return a JSON object of type `info.AppInfoResponse`.

### Authentication Methods
- **`@Failure 401 {object} HTTPError`** (Unauthorized)  
- **`@Failure 403 {object} HTTPError`** (Forbidden)  
  - These indicate that authentication is required and define possible authorization errors.
  - If **OAuth2 or JWT authentication** is applied globally, this route will inherit that security definition.

### Possible Error Responses
- **`@Failure 400 {object} HTTPError`** (Bad Request)  
- **`@Failure 401 {object} HTTPError`** (Unauthorized)  
- **`@Failure 403 {object} HTTPError`** (Forbidden)  
- **`@Failure 404 {object} HTTPError`** (Not Found)  
- **`@Failure 500 {object} HTTPError`** (Internal Server Error)  
  - These annotations describe potential failure cases, allowing Swagger to generate a response schema for different error scenarios.

### How This Appears in OpenAPI/Swagger UI
When Swagger processes this annotation, it generates:
1. A **GET** endpoint `/info` in the Swagger UI.
2. A clear description of what the endpoint does.
3. A structured response format indicating that the API returns **JSON**.
4. A list of possible HTTP response codes (`200`, `400`, `401`, `403`, `404`, `500`) with descriptions and expected response types.
5. If authentication is required (e.g., Keycloak, OAuth2, JWT), Swagger will mark this endpoint as protected and prompt the user for authentication.

![image](https://github.com/user-attachments/assets/10b7237f-f276-4cd3-aeec-3f6eef1a1cb9)


## 4. Defining Data Models in Swagger

> Anmerkung: Ich glaube, das brauchen wir hier nicht zu erklären. Wir sollten einfach nur auf die Dokumentation von Swagger verweisen.

Swagger automatically understands data structures referenced in API routes. However, we can customize names for better readability.

For example, the `info.AppInfoResponse` struct can be documented as **AppInfo** in Swagger using the `@Name` annotation:

```go
type AppInfoResponse struct {
	Version   string         `json:"version"`
	BuildTime string         `json:"buildTime"`
	GoVersion string         `json:"goVersion"`
	Git       GitResponse    `json:"git"`
	Server    ServerResponse `json:"server"`
} // @Name AppInfo
```

## 5. Generating Swagger Documentation

Our project uses [swaggo/swag](https://github.com/swaggo/swag) to generate Swagger documentation. To update the Swagger UI after modifying API annotations, run:

```sh
swag init
```

This command scans the code for annotations and regenerates the Swagger JSON definition, ensuring that the API documentation is always up to date.

## 6. Swagger Authentication with Keycloak
Our system secures API access using **Keycloak**, an identity and access management solution. When accessing protected API endpoints in Swagger, users must first authenticate via **OAuth2 (accessCode flow)**.

### Authentication Process:
1. Click the **"Authorize"** button in the Swagger UI.
2. Enter the required **client_id** and **client_secret**.
3. Swagger will request an **access token** from Keycloak.
4. The token is included in subsequent API requests for authentication.

Here’s an example of the Keycloak authentication popup in Swagger:

![Keycloak Authentication](https://github.com/user-attachments/assets/5fd9185e-f905-4981-9575-6fe38dc1b888)
