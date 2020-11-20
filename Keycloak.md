# Keycloak

Hit this endpoint to get all possible endpoints along with the configurations:

`https://iam-dev.stfdevops.net/auth/realms/stfdev/.well-known/openid-configuration`

## Login

```http
POST /auth/realms/stfdev/protocol/openid-connect/token HTTP/2
Host: iam-dev.stfdevops.net
content-type: application/x-www-form-urlencoded
```

**Form body**

```js
{
  client_id: "c360-dev-site-end",
  grant_type: "password",
  scope: "openid profile email",
  username: "sewakuttu-6172@yopmail.com",
  password: "Pass55w0rd!"
}
```

**Response**

```json
{
  "access_token": "...",
  "expires_in": 300,
  "refresh_expires_in": 1800,
  "refresh_token": "...",
  "token_type": "bearer",
  "id_token": "...",
  "not-before-policy": 0,
  "session_state": "da95c0d0-8248-41b6-b3c4-1bfec495b854",
  "scope": "openid email profile"
}
```

## Refresh
```http
POST /auth/realms/stfdev/protocol/openid-connect/token HTTP/2
Host: iam-dev.stfdevops.net
content-type: application/x-www-form-urlencoded
```

**Form body**

```js
{
  client_id: "c360-dev-site-end",
  grant_type: "refresh_token",
  refresh_token: "Refresh token obtained upon login"
}
```

**Response**

```json
{
  "access_token": "...",
  "expires_in": 300,
  "refresh_expires_in": 1800,
  "refresh_token": "...",
  "token_type": "bearer",
  "id_token": "...",
  "not-before-policy": 0,
  "session_state": "274fe7f0-d9a2-4480-b392-2882b9fdc592",
  "scope": "openid email profile"
}
```

## User data
Can also be used to check if a token is valid

```http
GET /auth/realms/stfdev/protocol/openid-connect/userinfo HTTP/2
Host: iam-dev.stfdevops.net
authorization: Bearer access_token
```

**Response**

```json
{
  "sub": "ca9573c9-ccf4-45f5-87e1-1e5a83157cb0",
  "email_verified": true,
  "preferred_username": "sewakuttu-6172@yopmail.com",
  "locale": "en",
  "email": "sewakuttu-6172@yopmail.com"
}
```