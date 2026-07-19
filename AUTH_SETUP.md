# Kisan Kart authentication setup

Kisan Kart uses its existing custom Node.js authentication server. Email sign-in and opaque HttpOnly sessions are handled in `server.js`; no second authentication provider is installed. Google OAuth uses Authorization Code flow, server-side token exchange, state validation, PKCE, Google ID-token validation, and the same database-backed role redirect logic as email sign-in.

Google login is enabled only when all three server variables exist and `APP_URL` is valid:

```env
GOOGLE_CLIENT_ID=your_google_web_client_id
GOOGLE_CLIENT_SECRET=your_google_web_client_secret
APP_URL=http://localhost:4173
```

The exact callback is:

```text
{APP_URL origin}/api/auth/google/callback
```

For the included local server it is `http://localhost:4173/api/auth/google/callback`. A production deployment must use its public HTTPS origin, for example `https://your-kisan-kart-domain.com/api/auth/google/callback`. Do not use localhost or `127.0.0.1` for production.

## Google Cloud Console

1. Open Google Cloud Console and create or select a project.
2. Open Google Auth Platform and configure the OAuth consent screen.
3. Choose the appropriate Internal or External user type.
4. Set the application name to Kisan Kart and add a support email.
5. Add the production domain under authorized domains.
6. Create an OAuth client and choose **Web application**.
7. Add `http://localhost:4173` as a local authorized JavaScript origin.
8. Add the deployed HTTPS origin as the production authorized JavaScript origin.
9. Add `http://localhost:4173/api/auth/google/callback` as a local authorized redirect URI.
10. Add `https://your-kisan-kart-domain.com/api/auth/google/callback` as the production redirect URI.
11. Copy `.env.example` to `.env` and insert the Client ID and Client Secret.
12. Set `APP_URL` to the exact origin used in that environment.
13. Restart the server with `npm start` and test Google login.

Preview deployments need their own stable HTTPS origin and matching callback entry. Avoid wildcard or user-controlled callback URLs.

## Security and account behavior

- The Client Secret remains server-side and is never returned by `/api/auth/config`.
- When variables are missing, the login page silently omits Google login and keeps email sign-in available.
- New Google identities are held as short-lived pending identities until Customer, Farmer, or Business Buyer is selected.
- Public users cannot select Admin, Collection Operator, or Delivery Partner.
- Google email verification is stored only when Google's validated ID token reports `email_verified`.
- Provider account IDs are unique, so repeated Google login reuses the same user and preserves its role.
- Existing email accounts are not silently linked to a new Google identity with the same email.
