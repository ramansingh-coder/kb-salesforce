# Salesforce REST API Authentication

## Overview

Salesforce uses OAuth 2.0 as its primary authentication mechanism for REST API access. All API calls require a valid access token obtained through one of several OAuth flows. The choice of flow depends on the application type, security requirements, and user interaction model.

---

## Connected App Setup

Before using any OAuth flow, you must create a Connected App in Salesforce.

### Steps to Create a Connected App

1. Navigate to **Setup > App Manager > New Connected App**
2. Fill in basic information:
   - **Connected App Name**: Your application name
   - **API Name**: Auto-populated
   - **Contact Email**: Admin email
3. Enable OAuth Settings:
   - **Enable OAuth Settings**: Checked
   - **Callback URL**: Your redirect URI (e.g., `https://yourapp.com/callback`)
   - **Selected OAuth Scopes**: Choose appropriate scopes
4. Save and wait 2-10 minutes for propagation

### Connected App Configuration Options

| Setting | Description |
|---------|-------------|
| **Consumer Key** | The `client_id` for OAuth flows |
| **Consumer Secret** | The `client_secret` for OAuth flows |
| **Callback URL** | Redirect URI after authentication |
| **IP Relaxation** | Controls IP-based access restrictions |
| **Refresh Token Policy** | Token expiration and rotation settings |
| **Session Policies** | Timeout and security settings |
| **Permitted Users** | All users vs admin-approved users |

### Important Notes

- The **Consumer Key** is available immediately after saving.
- The **Consumer Secret** can be revealed by clicking "Manage Consumer Details" (requires verification).
- For production, set **Permitted Users** to "Admin approved users are pre-authorized" and assign via Permission Sets or Profiles.

---

## OAuth 2.0 Scopes

| Scope | Description |
|-------|-------------|
| `api` | Access REST API resources |
| `refresh_token` (or `offline_access`) | Allow refresh tokens to be issued |
| `full` | Full access (all permissions) |
| `id` | Access identity URL service |
| `openid` | Access the user's unique identifier (OpenID Connect) |
| `profile` | Access user profile information |
| `email` | Access user email address |
| `web` | Access via web browser |
| `chatter_api` | Access Chatter REST API |
| `custom_permissions` | Access custom permissions |
| `wave_api` | Access Analytics REST API |
| `content` | Access user content |
| `cdp_query_api` | Access CDP query API |
| `cdp_ingest_api` | Access CDP ingest API |

---

## Token Endpoints

All OAuth token requests go to:

```
Production: https://login.salesforce.com/services/oauth2/token
Sandbox:    https://test.salesforce.com/services/oauth2/token
Custom:     https://{MyDomain}.my.salesforce.com/services/oauth2/token
```

Authorization endpoint:

```
Production: https://login.salesforce.com/services/oauth2/authorize
Sandbox:    https://test.salesforce.com/services/oauth2/authorize
```

---

## OAuth 2.0 Web Server Flow (Authorization Code)

The most common flow for web applications where a server can securely store the client secret. This is the recommended flow for most integrations.

### Flow Diagram

```
1. App redirects user to Salesforce authorization endpoint
2. User logs in and approves access
3. Salesforce redirects back with authorization code
4. App exchanges code for access token (server-side)
5. App uses access token for API calls
```

### Step 1: Redirect User to Authorization Endpoint

```
GET https://login.salesforce.com/services/oauth2/authorize
    ?response_type=code
    &client_id={consumer_key}
    &redirect_uri={callback_url}
    &scope=api%20refresh_token
    &state={random_string}
    &prompt=consent
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `response_type` | Yes | Must be `code` |
| `client_id` | Yes | Connected App consumer key |
| `redirect_uri` | Yes | Must match Connected App callback URL |
| `scope` | No | Space-separated list of scopes |
| `state` | Recommended | Random string to prevent CSRF |
| `prompt` | No | `login` forces re-auth, `consent` forces re-approval |
| `code_challenge` | No | PKCE code challenge (recommended) |

### Step 2: Receive Authorization Code

After user approval, Salesforce redirects to:

```
https://yourapp.com/callback?code={authorization_code}&state={state_value}
```

### Step 3: Exchange Code for Access Token

```bash
curl -X POST https://login.salesforce.com/services/oauth2/token \
  -d "grant_type=authorization_code" \
  -d "client_id=YOUR_CONSUMER_KEY" \
  -d "client_secret=YOUR_CONSUMER_SECRET" \
  -d "redirect_uri=https://yourapp.com/callback" \
  -d "code=AUTHORIZATION_CODE"
```

### Successful Response

```json
{
  "access_token": "00D5g00000XXXXX!AQEAQ...",
  "refresh_token": "5Aep861...",
  "signature": "abc123...",
  "scope": "api refresh_token",
  "id_token": "eyJhbGci...",
  "instance_url": "https://yourinstance.my.salesforce.com",
  "id": "https://login.salesforce.com/id/00D5g00000XXXXX/0055g00000YYYYY",
  "token_type": "Bearer",
  "issued_at": "1672531200000"
}
```

### Using PKCE (Proof Key for Code Exchange)

PKCE adds an additional layer of security and is recommended for all authorization code flows.

```bash
# Generate code_verifier (random 43-128 character string)
CODE_VERIFIER=$(openssl rand -base64 96 | tr -d '=/+' | head -c 128)

# Generate code_challenge from code_verifier
CODE_CHALLENGE=$(echo -n "$CODE_VERIFIER" | openssl dgst -sha256 -binary | base64 | tr -d '=' | tr '/+' '_-')

# Step 1: Include code_challenge in authorization request
# Add: &code_challenge={CODE_CHALLENGE}&code_challenge_method=S256

# Step 3: Include code_verifier in token request
curl -X POST https://login.salesforce.com/services/oauth2/token \
  -d "grant_type=authorization_code" \
  -d "client_id=YOUR_CONSUMER_KEY" \
  -d "client_secret=YOUR_CONSUMER_SECRET" \
  -d "redirect_uri=https://yourapp.com/callback" \
  -d "code=AUTHORIZATION_CODE" \
  -d "code_verifier=$CODE_VERIFIER"
```

---

## OAuth 2.0 User-Agent Flow (Implicit)

Used for client-side applications (JavaScript SPAs) where the client secret cannot be stored securely. The access token is returned directly in the URL fragment.

> **Note**: This flow does not support refresh tokens. Consider using the Authorization Code flow with PKCE instead for better security.

### Step 1: Redirect User

```
GET https://login.salesforce.com/services/oauth2/authorize
    ?response_type=token
    &client_id={consumer_key}
    &redirect_uri={callback_url}
    &scope=api
```

### Step 2: Receive Token in URL Fragment

After approval, Salesforce redirects to:

```
https://yourapp.com/callback#access_token=00D5g00000XXXXX!AQEAQ...
    &instance_url=https://yourinstance.my.salesforce.com
    &id=https://login.salesforce.com/id/00D5g00000XXXXX/0055g00000YYYYY
    &issued_at=1672531200000
    &token_type=Bearer
```

---

## OAuth 2.0 JWT Bearer Token Flow

Used for server-to-server integrations where no user interaction is needed. The app creates and signs a JWT assertion and exchanges it for an access token.

### Prerequisites

1. Create a self-signed certificate or use a CA-signed certificate.
2. Upload the certificate to the Connected App under "Use digital signatures."
3. Pre-authorize the Connected App for the integration user.

### Creating the JWT Assertion

The JWT must contain:

| Claim | Value |
|-------|-------|
| `iss` | Connected App consumer key |
| `sub` | Username of the Salesforce user |
| `aud` | `https://login.salesforce.com` or `https://test.salesforce.com` |
| `exp` | Expiration time (max 5 minutes from `iat`) |

### Token Request

```bash
curl -X POST https://login.salesforce.com/services/oauth2/token \
  -d "grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer" \
  -d "assertion=YOUR_JWT_ASSERTION"
```

### Example JWT Creation (Python)

```python
import jwt
import time

private_key = open("server.key", "r").read()

claim_set = {
    "iss": "YOUR_CONSUMER_KEY",
    "sub": "integration_user@yourcompany.com",
    "aud": "https://login.salesforce.com",
    "exp": int(time.time()) + 300
}

assertion = jwt.encode(claim_set, private_key, algorithm="RS256")
```

### Successful Response

```json
{
  "access_token": "00D5g00000XXXXX!AQEAQ...",
  "scope": "api",
  "instance_url": "https://yourinstance.my.salesforce.com",
  "id": "https://login.salesforce.com/id/00D5g00000XXXXX/0055g00000YYYYY",
  "token_type": "Bearer"
}
```

> **Note**: No refresh token is returned. Generate a new JWT when the access token expires.

---

## OAuth 2.0 Client Credentials Flow

Used for server-to-server integrations in API-only contexts. The Connected App itself authenticates without a specific user context. Available in API version 57.0+.

### Prerequisites

1. Connected App must have **Client Credentials Flow** enabled.
2. A **Run As** user must be assigned to the Connected App.
3. The Connected App must be authorized (via Permitted Users or Profiles/Permission Sets).

### Token Request

```bash
curl -X POST https://login.salesforce.com/services/oauth2/token \
  -d "grant_type=client_credentials" \
  -d "client_id=YOUR_CONSUMER_KEY" \
  -d "client_secret=YOUR_CONSUMER_SECRET"
```

### Successful Response

```json
{
  "access_token": "00D5g00000XXXXX!AQEAQ...",
  "instance_url": "https://yourinstance.my.salesforce.com",
  "id": "https://login.salesforce.com/id/00D5g00000XXXXX/0055g00000YYYYY",
  "token_type": "Bearer",
  "issued_at": "1672531200000"
}
```

> **Note**: No refresh token is returned. Request a new token when the access token expires.

---

## Username-Password Flow (Legacy)

> **Warning**: This flow is deprecated for production use. It is less secure because it requires storing user credentials in the application. Use JWT Bearer or Client Credentials flow instead.

### Token Request

```bash
curl -X POST https://login.salesforce.com/services/oauth2/token \
  -d "grant_type=password" \
  -d "client_id=YOUR_CONSUMER_KEY" \
  -d "client_secret=YOUR_CONSUMER_SECRET" \
  -d "username=user@example.com" \
  -d "password=passwordSECURITY_TOKEN"
```

> **Note**: The password must be concatenated with the user's security token (found under **My Settings > Personal > Reset My Security Token**).

### Successful Response

```json
{
  "access_token": "00D5g00000XXXXX!AQEAQ...",
  "instance_url": "https://yourinstance.my.salesforce.com",
  "id": "https://login.salesforce.com/id/00D5g00000XXXXX/0055g00000YYYYY",
  "token_type": "Bearer",
  "issued_at": "1672531200000"
}
```

> **Note**: No refresh token is returned with the Username-Password flow.

---

## Refresh Token Handling

Refresh tokens are only issued with the `refresh_token` (or `offline_access`) scope in the Authorization Code flow.

### Refreshing an Access Token

```bash
curl -X POST https://login.salesforce.com/services/oauth2/token \
  -d "grant_type=refresh_token" \
  -d "client_id=YOUR_CONSUMER_KEY" \
  -d "client_secret=YOUR_CONSUMER_SECRET" \
  -d "refresh_token=YOUR_REFRESH_TOKEN"
```

### Successful Response

```json
{
  "access_token": "00D5g00000XXXXX!NEW_TOKEN...",
  "signature": "abc123...",
  "scope": "api refresh_token",
  "instance_url": "https://yourinstance.my.salesforce.com",
  "id": "https://login.salesforce.com/id/00D5g00000XXXXX/0055g00000YYYYY",
  "token_type": "Bearer",
  "issued_at": "1672534800000"
}
```

> **Note**: A new refresh token may or may not be returned. If returned, use the new one; the old one may be revoked.

### Refresh Token Policies (Connected App Settings)

| Policy | Description |
|--------|-------------|
| **Refresh token is valid until revoked** | Default. Token never expires. |
| **Immediately expire refresh token** | No refresh token issued. |
| **Expire refresh token after N hours** | Token expires after specified time. |
| **Expire refresh token if not used for N hours** | Token expires after idle period. |

### Revoking Tokens

```bash
# Revoke access token or refresh token
curl -X POST https://login.salesforce.com/services/oauth2/revoke \
  -d "token=YOUR_TOKEN"
```

---

## Session Management

### Access Token Lifetime

- Default session timeout is **2 hours** (configurable in Setup > Session Settings).
- Access tokens inherit the session timeout of the Salesforce org.
- When an access token expires, use the refresh token to obtain a new one.

### Checking Token Validity

Use the identity URL to verify a token is still valid:

```bash
curl https://login.salesforce.com/services/oauth2/userinfo \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Token Introspection

```bash
curl -X POST https://login.salesforce.com/services/oauth2/introspect \
  -d "token=YOUR_ACCESS_TOKEN" \
  -d "client_id=YOUR_CONSUMER_KEY" \
  -d "client_secret=YOUR_CONSUMER_SECRET" \
  -d "token_type_hint=access_token"
```

---

## Security Best Practices

1. **Use the appropriate OAuth flow** for your application type:
   - Web server apps: Authorization Code with PKCE
   - Server-to-server: JWT Bearer or Client Credentials
   - Never use Username-Password in production

2. **Protect credentials**:
   - Never expose `client_secret` in client-side code
   - Store tokens securely (encrypted at rest)
   - Never log access tokens or refresh tokens

3. **Minimize scope**:
   - Request only the scopes you need
   - Avoid using `full` scope unless absolutely necessary

4. **Implement token lifecycle management**:
   - Handle token expiration gracefully
   - Implement automatic token refresh
   - Revoke tokens when no longer needed

5. **Use HTTPS everywhere**:
   - All OAuth endpoints require HTTPS
   - Never transmit tokens over unencrypted connections

6. **Configure Connected App securely**:
   - Set IP restrictions where possible
   - Use "Admin approved users are pre-authorized" for production
   - Set appropriate refresh token policies
   - Enable "Require Secret for Web Server Flow" and "Require Secret for Refresh Token Flow"

7. **Implement PKCE**:
   - Always use PKCE with the Authorization Code flow
   - Required for mobile and SPA applications
   - Recommended for all applications

8. **Monitor and audit**:
   - Review login history in Setup > Login History
   - Monitor Connected App usage via Setup > Connected Apps OAuth Usage
   - Set up Event Monitoring for API usage tracking

---

## Quick Reference: Choosing an OAuth Flow

| Use Case | Recommended Flow |
|----------|-----------------|
| Web application with server backend | Authorization Code (with PKCE) |
| Single Page Application (SPA) | Authorization Code with PKCE |
| Mobile application | Authorization Code with PKCE |
| Server-to-server (no user) | JWT Bearer or Client Credentials |
| Automated scripting (dev/test only) | Username-Password (legacy) |
| Integration with named user context | JWT Bearer |
| Integration without user context | Client Credentials |

---

## Making API Calls with the Access Token

Once you have an access token, include it in the `Authorization` header:

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/ \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json"
```

The `instance_url` from the token response tells you which Salesforce instance to make API calls against. Always use this URL as the base for your API calls.
