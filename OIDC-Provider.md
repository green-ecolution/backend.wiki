An **OpenID Connect (OIDC) provider** is a service that helps with **identity** and **authentication**. It is based on the **OAuth 2.0 protocol** and provides a standard way to verify users securely. It allows Single Sign-On (SSO), so users can log in once and access different services. It also provides tokens that allow users to access APIs securely.

Our system uses **Keycloak** as an OIDC provider. Keycloak is an open-source tool for managing identities and access. It helps with authentication (logging in), authorization (giving permissions), role management, and security features like Multi-Factor Authentication (MFA).

**Keycloak** is integrated into our backend system using a central configuration structure. This structure defines all important endpoints and access details. These values are loaded from a **YAML configuration file**. The file contains:

- The base URL of the Keycloak server  
- The name of the realm  
- Authentication and token endpoints  
- Client IDs and secrets for the frontend and backend  

Here is the struct used for this configuration in our system:

```go
type OidcProvider struct {
	BaseURL    string        `mapstructure:"base_url"`
	DomainName string        `mapstructure:"domain_name"`
	AuthURL    string        `mapstructure:"auth_url"`
	TokenURL   string        `mapstructure:"token_url"`
	PublicKey  OidcPublicKey `mapstructure:"public_key"`
	Frontend   OidcClient    `mapstructure:"frontend"`
	Backend    OidcClient    `mapstructure:"backend"`
}
```

Our system uses **gocloak**, a Go client library designed to interact with the **Keycloak REST API**. gocloak allows direct and structured communication with Keycloak without needing manual HTTP requests.  

It provides an easy way to handle:  
- **Authentication** (logging in users)  
- **Token management** (handling access and refresh tokens)  
- **User and role management** (assigning roles and permissions)  
- **Session control** (managing user sessions)  

The library we use is:  
`"github.com/Nerzal/gocloak/v13"`

### Authentication Process with Keycloak  

#### Login Request and Redirection to the Keycloak Login Page  

The user wants to log in. The **frontend** sends a request to our **backend** to get the **Keycloak login URL**. Our backend generates this URL and returns it to the frontend.  

Here is the login handler for generating the **login URL**:  

```go
func Login(svc service.AuthService) fiber.Handler {
	return func(c *fiber.Ctx) error {
		ctx := c.Context()
		redirectURL, err := url.ParseRequestURI(c.Query("redirect_url"))
		if err != nil {
			return errorhandler.HandleError(service.NewError(service.BadRequest, errors.Wrap(err, "failed to parse redirect url").Error()))
		}

		req := domain.LoginRequest{
			RedirectURL: redirectURL,
		}

		resp := svc.LoginRequest(ctx, &req)
		response := entities.LoginResponse{
			LoginURL: resp.LoginURL.String(),
		}

		return c.JSON(response)
	}
}
```

Via the **login URL** the user will be redirected to the **Keycloak login page**. There, they enter their username and password. If the login is successful, Keycloak redirects the user back to the web application (frontend).

#### Exchanging the Authorization Code for an Access Token  

After a successful login, **Keycloak redirects the user** to the previously provided **redirect URL**. Along with this redirection, **an authorization code** is sent.  

Our backend receives this **authorization code** and sends it back to **Keycloak**, along with:  
- The **Client ID**  
- The **Client Secret**  
- The **Redirect URL**  

Keycloak then verifies the request and returns:  
- An **Access Token** (used to authenticate API requests)  
- A **Refresh Token** (used to get a new Access Token when the old one expires)  

The **Access Token** is attached to every API request to prove that the user is authorized. However, it is **only valid for a limited time**.  

#### Checking Token Validity and Refreshing the Token  

Before accepting an API request, our system checks if the **Access Token is still valid**. This is done using **Token Introspection**, where the token is sent to **Keycloak** for validation.  

```go
rptResult, err := client.RetrospectToken(ctx, token, r.cfg.OidcProvider.Frontend.ClientID, r.cfg.OidcProvider.Frontend.ClientSecret, r.cfg.OidcProvider.DomainName)
if err != nil {
	log.Error("failed to retrospect given token", "error", err, "token", token)
	return nil, err
}
```

If the Access Token has expired, the system checks if the Refresh Token is still valid. If so, a new Access Token can be requested from Keycloak, without the user needing to log in again.
```go 
client := gocloak.NewClient(r.cfg.OidcProvider.BaseURL)

token, err := client.RefreshToken(ctx, refreshToken, r.cfg.OidcProvider.Frontend.ClientID, r.cfg.OidcProvider.Frontend.ClientSecret, r.cfg.OidcProvider.DomainName)
if err != nil {
	log.Error("failed to refresh given token", "error", err, "refresh_token", refreshToken)
	return nil, err
}
```
This process ensures that users stay logged in without needing to re-enter their credentials every time their token expires.



### **User and Role Management with Keycloak**  

In addition to authentication, Keycloak also **manages users and roles**. New users are created via the Keycloak API and receive a unique user ID and a password. Additionally, user roles are assigned to define what permissions a user has.
 

```go
userID, err := client.CreateUser(ctx, clientToken.AccessToken, r.cfg.OidcProvider.DomainName, *keyCloakUser)

client.SetPassword(ctx, clientToken.AccessToken, userID, r.cfg.OidcProvider.DomainName, password, false)
```

Our system can retrieve a **list of all users**, **filter users by roles**, or identify them by their IDs. If a user is deactivated, they lose access to the system.

```go
client.GetUsers(ctx, token.AccessToken, r.cfg.OidcProvider.DomainName, gocloak.GetUsersParams{})

client.GetUserByID(ctx, token.AccessToken, r.cfg.OidcProvider.DomainName, id)

client.Logout(ctx, r.cfg.OidcProvider.Frontend.ClientID, r.cfg.OidcProvider.Frontend.ClientSecret, r.cfg.OidcProvider.DomainName, refreshToken)

```

Die Verwendung von Keycloak als OIDC Provider verbessert die Sicherheit, vereinfacht die Benutzer- und Rollenverwaltung und ermöglicht eine effiziente Token-basierte Zugriffskontrolle.


> **Anmerkung** Kon beschreibt weiter Keycloak webseite (attribute, rollen) ...