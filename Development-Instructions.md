# Required software

* [PostgreSQL](https://www.postgresql.org/download/)
* [.NET 7.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
* [Node.js](https://nodejs.org/en)

# Recommended tools

* .NET IDE, such as [Visual Studio](https://visualstudio.microsoft.com/vs/) or [JetBrains Rider](https://www.jetbrains.com/rider/)
* [pgAdmin](https://www.pgadmin.org/download/) or similar for database management

# Setting up a Discord application

You will need to use your own Discord application for development, as application IDs and tokens are not (and should not be) included in version control.

1. Create a new application in the [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a bot for the application
3. Safely store the bot token for development
4. Copy and safely store the application's OAuth2 client secret for development

# Backend development

## Setting up the database

1. Create a new database called `core_mod` in your PostgreSQL instance
2. Configure the default connection string to use a suitable user in your Postgres instance. You can do this by adding a `ConnectionStrings:DefaultConnection` value in the user secrets file of the Web project.
   * Do not change the `DefaultConnection` value in the `appsettings.json` file, as this file is in version control and may be overwritten by other developers for their own environment.
3. Verify that the database user has permissions to modify the database schema.
4. The required tables will be created based on the latest migrations when the application is started.
   * You can also update the database schema manually by running the `dotnet ef database update` command in the `Infrastructure` project directory.

## Setting up the user secrets file

The default configurations should not be overwritten in the `appsettings.json` file without good reason. For local development, use the user secrets file of the Web project to override the default configurations.

The following configurations are the most important ones to set up:

* `ConnectionStrings:DefaultConnection` - Connection string for your development database.
* `Discord:BotToken` - The token of the Discord bot. Used to connect to Discord.
* `Discord:DebugGuildId` - ID of the Discord guild you're using for development. Slash commands and other interactions are only registered in this guild during development, as registering interactions globally can be too slow for development.
* `Authentication:Oauth:ClientId` - Client ID of your Discord OAuth2 application.
* `Authentication:Oauth:ClientSecret` - Client secret of your Discord OAuth2 application.
* `Authentication:Jwt:SigningKey` - Used for signing JSON web tokens. Should be a base64-encoded string.

Other configurations can be overridden at your discretion.

## Running the application

1. Open the solution in your IDE of choice
2. Make sure that the `Web` project is set as the startup project
3. Run the application

## Making changes to the database schema

CoreMod uses a code-first approach to database schema management. This means that the database schema is defined in code, and the database is updated based on the code.

* Data models are defined in the `Domain` project
* Migrations and the database context are defined in the `Infrastructure` project
* Column configurations for the models should primarily be done using data annotations in the model classes
  * Fluent API configurations should only be used if data annotations are not sufficient

### Creating a new migration

Making changes to the data models or the database context will require a new migration to be created. This can be done using the `dotnet ef migrations add <migration name>` command in the `Infrastructure` project directory.

Migration names should briefly describe the changes made in the migration and should be written in PascalCase. For example, a migration that adds a new table for storing user data could be named `AddUserData`. A migration that adds a new column to an existing table could be named `AddUserNameToModerationLog`.

## Making changes to the REST API

Refer to [API endpoint changes](#api-endpoint-changes) for the steps required to update the REST API.

# Frontend development

## Frontend development guidelines

- Frontend code should not cause any ESLint errors or warnings.
- Frontend code should be formatted using the Prettier rules defined in `src/ReactUi/.prettierrc`.
- All pages should be responsive and compatible with all reasonable viewport sizes.
- Good web vitals for each page should be pursued.
- Each page should have good accessibility. Using the [Material UI](https://mui.com/core/) components where possible can help with this.
- Requests should be made to the backend REST API using the auto-generated services.

## Setting up environment variables

Some environment variables are required in order for the frontend to work correctly with the backend.

1. Navigate to the root directory of the web UI. (src/ReactUi)
2. Add a `.env.local` file to the web UI root directory.
3. Add the following variables to the file:
   ```env
   VITE_CLIENT_ID=0 # Replace with client ID of your Discord OAuth2 application
   VITE_INVITE_URL=https://example.com # Optional. Invite link to add the bot to a new server

   # Home page footer links. All optional.
   VITE_GITHUB_URL=https://example.com # Link to the source code on GitHub
   VITE_BUG_REPORT_URL=https://example.com # Link to create a bug report
   VITE_FEATURE_REQUEST_URL=https://example.com # Link to create a feature request
   VITE_DOCUMENTATION_URL=https://example.com # Link to documentation
   ```

Since the frontend uses Vite, environment variable names need to be prefixed with `VITE_` in order to be loaded correctly. The other environment variables needed for development and Discord authentication are included in the `.env` and `.env.development` files. **These files are in version control, so do not include any secrets in them.**

## Running the frontend

1. Navigate to the frontend directory. (src/ReactUi)
2. Run `npm install` to install the frontend dependencies.
3. Run `npm run dev` to run the development server locally on port 3000.

## API endpoint changes

The client-side code for sending requests to the bot's REST API is auto-generated using [openapi-typescript-codegen](https://www.npmjs.com/package/openapi-typescript-codegen). Follow these steps when making any changes to the API endpoints:

1. Make the required changes to controllers and DTOs.
2. Start the backend development server.
3. In the frontend root directory, run `npm run generate-client` to update the generated client-side code for the REST API.

**Do not make any manual changes to the `src/ReactUi/src/api` directory or its contents.** Files in this directory are auto-generated and may be overwritten when regenerating the code.