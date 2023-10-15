# Required software

* [SQL Server Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) or a different SQL Server instance
* [.NET 7.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
* [Node.js](https://nodejs.org/en)

# Recommended tools

* .NET IDE, such as [Visual Studio](https://visualstudio.microsoft.com/vs/) or [JetBrains Rider](https://www.jetbrains.com/rider/)
* [SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16) or similar for database management

# Backend development

## Setting up the database

1. Create a new database called `CoreMod` in your SQL Server instance
2. If you are using a different SQL Server instance than SQL Server Express, you will need to use a different connection string than the default one. You can do this by adding a `ConnectionStrings:DefaultConnection` value in the user secrets file of the Web project.
   * Do not change the `DefaultConnection` value in the `appsettings.json` file, as this file is in version control and may be overwritten by other developers for their own environment.
3. Verify that the database user has permissions to modify the database schema.
4. The required tables will be created based on the latest migrations when the application is started.
   * You can also update the database schema manually by running the `dotnet ef database update` command in the `Infrastructure` project directory.

## Setting up a Discord application

You will need to use your own Discord application for development, as application IDs and tokens are not (and should not be) included in version control.

1. Create a new application in the [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a bot for the application
3. Copy the bot token

## Setting up the user secrets file

The default configurations should not be overwritten in the `appsettings.json` file without good reason. For local development, use the user secrets file of the Web project to override the default configurations.

The following configurations are the most important ones to set up:

* `Discord:BotToken` - The token of the Discord bot. Used to connect to Discord.
* `Discord:DebugGuildId` - ID of the Discord guild you're using for development. Slash commands and other interactions are only registered in this guild during development, as registering interactions globally can be too slow for development.
* `Jwt:SigningKey` - Used for signing JSON web tokens. Should be a base64-encoded string.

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
