# Kick Messages

Customize server kick messages for various scenarios.

## Account Linking
```toml
[kickMessages]
# No linked account
kickLinkCode = "Link your account: /link %s in Discord"
# Account unlinked while online
kickUnlinked = "Account unlinked. Relink to rejoin."
# Missing required roles
kickMissingRoles = "Missing required Discord roles."
```

## Discord Status
```toml
[kickMessages]
# Active timeout when joining
kickTimedOut = "You're timed out. Rejoin when timeout expires."
# Timeout received while online
kickOnTimeOut = "Timed out on Discord."
# Left Discord while online
kickOnLeave = "Discord account left the server."
```

## Floodgate (Mixed Account Types)
```toml
[integrations.floodgate]
# Mixed account joining restriction
joiningMixedAccountTypesKickMessage = "Can't join with mixed account types"
```

## Examples
```toml
[kickMessages]
kickLinkCode = """
🔗 Link Required
Use: /link %s
Discord: discord.gg/server
"""

kickMissingRoles = """
🚫 Access Denied
Get @Verified role in Discord
discord.gg/server
"""

kickTimedOut = """
⏰ Discord Timeout
Wait for timeout to expire
Check Discord for details
"""
```

Kick messages are displayed when a player is actively kicked by the mod or when they can't join the server due to various reasons, such as being unlinked, timed out, etc. (see [Linking](Linking))

Placeholders for all messages are shown in the config.

### These messages can be edited:
- `kickMessages.kickMissingRoles`: Displayed when required roles are not fulfilled
- `kickMessages.kickLinkCode`: Shown when a member is not linked (includes the link code)
- `kickMessages.kickUnlinked`: Appears when a member is kicked due to unlinking
- `kickMessages.kickTimedOut`: Shown when members can't join due to a Discord timeout
- `kickMessages.kickOnTimeOut`: Displayed when members are kicked due to a Discord timeout
- `kickMessage.kickOnLeave`: Appears when an account is kicked because their associated Discord account left the server
