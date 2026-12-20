# OAuth 2.0

> What is OAuth?
> 

OAuth is an authorization framework that allows third-party applications to access specific resources from a user's account without requiring the user's login credentials.

**Three main parties**

| Party | Responsibility |
| --- | --- |
| Client application | Wants to access user data |
| Resource owner | User who owns the data |
| OAuth service provider | Controls the data and provides OAuth services |

The OAuth service provider provides two components:

- Authorization server: Handles authorization.
- Resource server: Hosts and provides access to protected user data.

**How do OAuth authentication vulnerabilities arise?**

- **Incorrect configuration:** Developers fail to configure optional OAuth security settings properly.
- **Missing security controls**: Developers rely on OAuth's basic functionality without implementing additional security measures.
- **Insufficient input validation**: User input and OAuth-related data are not validated robustly.
- **Improper implementation:** Developers misunderstand or incorrectly implement OAuth grant flows and their security requirements.
- **Exposing sensitive data:** Sensitive information is transmitted through the browser, creating opportunities for interception.

**How to Identify OAuth Authentication?**

- The OAuth flow begins with a request to the `/authorization` endpoint.
- Identify these important parameters:

| Parameter | Purpose |
| --- | --- |
| `client_id` | Identifies the client application |
| `redirect_uri` | Callback URL |
| `response_type` | Defines the requested response type |
| `scope` | Specifies requested access |
| `state` | State parameter included in the authorization request |

OAuth discovery endpoints:

Once you know the hostname of the authorization server, you should always try sending a `GET` request to the following standard endpoints:

```go
/.well-known/oauth-authorization-server
/.well-known/openid-configuration
```

**Flawed CSRF protection**

> A missing or improperly implemented OAuth `state` parameter can allow an attacker to initiate an OAuth flow and trick a victim into completing it.
> 

**Flow:** 

> Missing `state` → CSRF → attacker initiates OAuth flow → victim completes flow → social account linked to victim's application account → account takeover.
> 

```go
<iframe src="https://vulnerable.com/oauth-linking?code=PsIVKFZjfW3SzDX3WP3C96WxQ4HIC_V5_eyRia0Oxly"></iframe>
```
