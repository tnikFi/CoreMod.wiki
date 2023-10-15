The web-based control panel uses OAuth2 authorization code flow with PKCE to allow users to log in using their Discord account.

## Logging in

1. When logging in, the user is redirected to Discord's login page.
2. After logging in with Discord, the user is redirected back to the web control panel with an authorization code.
3. The authorization code and code verifier are sent to the backend's `api/Token` endpoint.
4. The backend gets an access token from Discord using the user's authorization code.
5. The user's profile information is retrieved using the access token.
6. A JSON web token that contains the user's identity claims is generated.
7. The access token, refresh token, JWT and other authentication information is sent to the client.
8. The client uses the JWT to access other API endpoints.

## Signing out

Access tokens are cleared from the browser's local storage during the sign out process. The access token is sent to the backend due to the [react-oauth2-code-pkce](https://www.npmjs.com/package/react-oauth2-code-pkce) library sending a GET request to revoke the token, which doesn't comply with [RFC 7009 section 2.1](https://datatracker.ietf.org/doc/html/rfc7009#section-2.1) which Discord uses. The backend is used to send an RFC 7009 compliant request to the token revocation endpoint.

1. A GET request is sent to the backend's `/Logout` endpoint with the user's access token.
2. The backend revokes the user's access token using Discord's token revocation endpoint.
3. The user is redirected to the web UI's home page.