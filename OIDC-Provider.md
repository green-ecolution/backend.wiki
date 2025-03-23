An **OpenID Connect (OIDC) provider** is a service that helps with **identity** and **authentication**. It is based on the **OAuth 2.0 protocol** and provides a standard way to verify users securely. It allows Single Sign-On (SSO), so users can log in once and access different services. It also provides tokens that allow users to access APIs securely.


In our backend system, the **OIDC provider** is set up using a central configuration structure. This structure defines all important endpoints and access details. These values are loaded from a **YAML configuration file**. The file contains:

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

After a successful login, the provider gives out tokens. These tokens are used by the system to check who the user is and what they are allowed to do. They also allow the user to access APIs securely without needing to log in every time.

Our backend doesn't care which OIDC provider we use — it just expects the provider to do certain things. For example, it should be able to redirect users to a login page, give us tokens after login, and allow us to check if a token is still valid. It may also support managing users and roles, but that depends on the provider.

Since the logic in our backend is based on general OIDC rules, we can switch to another provider in the future if needed, without changing much code. This flexibility is important and helps us keep the system modular and easy to update.


The Authorization Code Flow is the standard way users log in through an OIDC provider. It uses a redirect-based process where the user logs in on the provider’s login page, and the application later exchanges a code for an access token. This flow keeps user credentials secure and is widely used in web applications. [Section 4.1 Authorization Code Grant](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1)

For a full explanation of the flow, you can read the official OAuth 2.0 documentation here:

> **Anmerkung** Kon beschreibt weiter Keycloak webseite (attribute, rollen) ...