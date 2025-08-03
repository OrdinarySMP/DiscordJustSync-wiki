# Discord: JustSync

## Features
- Bidirectional chat sync between Discord and Minecraft
- Webhook support with player avatars
- Account linking with Discord role-based whitelist
- Command execution from Discord
- Command logging to Discord
- Player join/leave/death/advancement messages
- Message stacking to reduce spam
- Player count in bot status
- Format code protection
- Alt account support
- Timeout and role management integration
- Waypoint formatting

## Quick Setup
1. Download from [Modrinth](https://modrinth.com/mod/discord-justsync)
2. Install in server `mods/` folder
3. Run once to generate config
4. Configure `botToken` and `serverChatChannel` in `config/discord-js/discord-justsync.toml`
5. Restart server

**Note**: After further edits to the config simply use `/discord reload` ingame or `/reload` on discord.  
**Required**: `botToken` and `serverChatChannel` must be configured or server won't start.

## Discord Bot Requirements
Create bot at [Discord Developer Portal](https://discord.com/developers/applications/) or see [[how to set up]]:
- Enable `SERVER MEMBERS INTENT` and `MESSAGE CONTENT INTENT`
- Invite with permissions: Send Messages, Manage Webhooks, Manage Nicknames, Manage Roles
- Never share your bot token

## Account Linking
Default: `linking.enableLinking = true`
- Players get unique codes to link Discord accounts
- Control access with `linking.requiredRoles`
- Auto-rename Discord users to Minecraft names (`linking.renameOnJoin`)
- Support for alt accounts (`linking.maxAlts`)

## Commands
### Minecraft
- `/discord reload` reload the configs
- `/discord unlink` remove the link of your minecraft account
- `/discord unlink <player>` remove a link from a discord user to a minecraft account (op required)
### Discord
- `/link <code>` used to link to your minecraft account
- `/unlink` unlink yourself
- `/list` List the currently online players
- `/justysnc alts` Receive list of all known alt accounts (moderate member permission required) 
- `/justsync get <player>` query link data for other players (moderate member permission required) 
- `/justsync unlink <player>` unlink a player (moderate members permission required)
- `/reload` reload the config file (admin only)

### Console
You can configure commands to be run in minecraft in the config under `commands.commandList`.
These commands can be run by any admin or user with the `commands.opRole`.
Commands can only be run from the `commands.consoleChannel`.
By default, there are these 4 commands: `stop`, `kill`, `kick`, `ban` but you can configure more of remove them.
The default command prefix is `//` so you can for example type `//kick Notch` to kick Notch from the minecraft server.

## Integrations
This mod has integrations for following mods:
- [Vanish](https://modrinth.com/mod/vanish)
- [LuckPerms](https://modrinth.com/plugin/luckperms)
- [Floodgate/Geyser](https://geysermc.org)

Checkout the details on the [[mod integrations]] page.


## Problems and Suggestions
If you encounter any problems or bugs or have a suggestion for this mod feel free to open an Issue on our [GitHub repository](https://github.com/OrdinarySMP/DiscordJustSync) or join our [Discord server](https://discord.gg/mvvwATzjsf).
