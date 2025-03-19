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

