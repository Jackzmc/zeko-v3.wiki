Here is all the environmental variables you can set:

## General

* **DISCORD_BOT_TOKEN** The discord bot token (required)
* **DISCORD_BOT_TOKEN** Comma separated list of discord intent flags
    * Example: `DISCORD_INTENTS=GUILD_MEMBERS,GUILD_VOICE_STATES`
* **BOT_PREFIX** Used for traditional commands, the prefix to check on messages. Default to `>`
* **DISABLE_LOADER_HOT_RELOAD** Disables the auto reloader (currently broken in v4)

### CommandManager
* **DISCORD_FORCE_SLASH_GUILD** The guild to register all slash commands, will be added to `guilds: Snowflake[]` property, preventing them from being global. Useful for development to avoid global cache
* **DISCORD_CLEAR_SLASH_GLOBAL** Will wipe all pre-existing global commands before registering any global commands
* **DISCORD_CLEAR_SLASH_GUILD** Will wipe all pre-existing commands for the guild id of itself (DISCORD_CLEAR_SLASH_GUILD) 
* **DISCORD_FORCE_SLASH_REGISTER** Will forcefully register all commands, bypassing internal cache
* **DEBUG_SLASH_REGISTER** Log all slash command registrations, including cache skips

## Database

JSON and Sqlite provider will store their data in the data folder as data.json and data.db respectively.

* **ZEKO_DB_PROVIDER** The type of database to use
    * Valid options:
        * mysql
        * sqlite (default)
        * json
#### Properties for mysql provider
* MSQL_HOST
* MYSQL_PORT
* MYSQL_USER
* MYSQL_PASSWORD
* MYSQL_DATABASE

## Misc
* **LOG_12_HOUR** Should it log with 12 hour or 24 hour (defaults to 24 hour)
