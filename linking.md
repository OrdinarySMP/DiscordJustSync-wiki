# Account Linking

Discord-Minecraft account connection system.

## Process
1. Player joins server without linked account
2. Server generates unique code and kicks player with message
3. Player uses `/link <code>` in Discord
4. Player is checked for all required roles
5. Accounts linked, player can join

## Configuration
```toml
[linking]
# Enable linking requirement
enableLinking = true
# Unlink when leaving Discord
unlinkOnLeave = true
# Log linking events
logLinking = false
linkingLogChannel = "channel_id"
# Code expiry (minutes)
linkCodeExpireMinutes = 10
```

## Access Control
```toml
[linking]
# Required Discord roles
requiredRoles = ["role_id_1", "role_id_2"]
# Minimum roles needed (-1 = all, 1 = any)
requiredRolesCount = -1
# Roles given on join
joinRoles = ["player_role"]
# Set Discord nick to MC name
renameOnJoin = true
# Block timed-out members
disallowTimeoutMembersToJoin = true
```

## Alt Accounts
```toml
[linking]
# Max alts per Discord user
maxAlts = 1
# Per-role limits
[linking.maxAltsForRoles]
"vip_role" = 2
"staff_role" = 5
```

**Alt behavior**:
- Share Discord user's roles/status
- All unlinked when main unlinked
- Timeouts affect all linked accounts

## Response Messages
```toml
[linkResults]
linkSuccess = "Successfully linked to %name%"
linkNotAllowed = "Missing required roles"
failedUnknownCode = "Unknown code"
failedTooManyLinked = "Too many linked accounts"
```
