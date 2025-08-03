# LuckPerms Integration

Enabled by default. Requires [LuckPerms](https://luckperms.net/) installed.

## Features
- **Alt Groups**: Alt accounts get assigned to specified groups
- **Role Sync**: Discord roles sync to LuckPerms groups in real-time

## Configuration
```toml
[integrations]
enableLuckPermsIntegration = true

[integrations.luckPerms]
# Groups for alt accounts
altGroups = ["alt", "limited"]

# Discord role → LuckPerms groups
[integrations.luckPerms.syncedRoles]
"123456789012345678" = ["member"]
"987654321098765432" = ["vip", "donator"]
"admin_role_id" = ["admin", "staff"]
```

## Alt Groups
Alt accounts automatically receive configured groups when linking:
- Applied only to non-first linked accounts
- Removed when account unlinked
- Useful for restricting alt permissions

## Role Synchronization
Real-time sync when Discord roles change:
- Role added → Groups added
- Role removed → Groups removed
- Affects all linked accounts for that Discord user
- Multiple groups per role supported

## Troubleshooting
- Verify role IDs are correct
- Ensure LuckPerms groups exist
- Check bot can read Discord roles

## Requirements
- [LuckPerms](https://modrinth.com/plugin/luckperms) by lucko
