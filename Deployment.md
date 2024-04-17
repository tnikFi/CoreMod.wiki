## Backend configuration

When deploying the compiled backend executable to production, some settings in the application's `appsettings.json` must be changed to work correctly. The following are the bare minimum changes that need to be made, but other changes can be made as required:

```json
{
  "AllowedHosts": "*",
  "Discord": {
    "BotToken": "Example token"
  },
  "ConnectionStrings": {
    "DefaultConnection": "Your PostgreSQL connection string here"
  },
  "Authentication": {
    "Oauth": {
      "ClientId": "Example id",
      "ClientSecret": "Example secret",
      "RedirectUri": "URL to redirect to after login, usually the base URL of the site"
    },
    "Jwt": {
      "SigningKey": "A secure key for signing JWTs",
      "Issuer": "The issuer of the JWTs, usually the site's URL",
      "Audience": "The audience of the JWTs, usually the site's URL"
    }
  }
}
```

## Frontend configuration

Frontend code needs to be configured for production during the build step using environment variables or .env files. The following variables must be set when creating a production build:

```env
# Overrides of .env.development
VITE_TOKEN_ENDPOINT=https://example.com/api/Token # API endpoint for authentication
VITE_LOGOUT_ENDPOINT=https://example.com/Logout # API endpoint for logging out
VITE_REDIRECT_URI=https://example.com # URL to redirect to after logging in with Discord

# Overrides of .env.local
VITE_CLIENT_ID=12345678987654321 # Client ID of the OAuth application
VITE_INVITE_URL=https://example.com # URL to invite the bot to a server
VITE_GITHUB_URL=https://example.com # GitHub repository URL to display on the homepage
VITE_BUG_REPORT_URL=https://example.com # Bug report link displayed on the homepage
VITE_FEATURE_REQUEST_URL=https://example.com # Feature request link displayed on the homepage
VITE_DOCUMENTATION_URL=https://example.com # Link to documentation
```

## Serving static files

In a production environment the backend will serve static files from the `wwwroot` directory, which should be in the same directory as the executable. This means that the frontend production build files (contents of `dist` after running `npm run build`) should be copied into a directory named `wwwroot`.