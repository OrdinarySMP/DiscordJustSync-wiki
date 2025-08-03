# Floodgate Integration

Enables Bedrock player support via [Floodgate](https://modrinth.com/mod/floodgate) + [Geyser](https://geysermc.org/).

## Features
- Link Java and Bedrock accounts to same Discord user
- Control mixed account type policies
- Separate linking and joining restrictions
- Possible restriction bypass configuration with Discord roles

## Configuration
```toml
[integrations.floodgate]
# Allow linking Java + Bedrock to same Discord user
allowLinkingMixedAccountTypes = true
# Roles that bypass linking restriction
allowLinkingMixedAccountTypesBypass = ["special_role"]
# Error message for linking restriction
linkingMixedAccountTypesDenyMessage = "Mixed account types not allowed"

# Allow Java + Bedrock online simultaneously  
allowJoiningMixedAccountTypes = true
# Roles that bypass joining restriction
allowJoiningMixedAccountTypesBypass = ["special_role"]
# Kick message for joining restriction
joiningMixedAccountTypesKickMessage = "Can't join with mixed account types"
```

## Policies

### Separate Account Types
```toml
# Users can only link one account type
allowLinkingMixedAccountTypes = false
# Users can only have one account type online
allowJoiningMixedAccountTypes = false
```

### Flexible Linking
```toml
# Allow linking both Java and Bedrock
allowLinkingMixedAccountTypes = true
# But only one online at a time
allowJoiningMixedAccountTypes = false
```

### Full Cross-Platform
```toml
# Allow everything
allowLinkingMixedAccountTypes = true
allowJoiningMixedAccountTypes = true
```

## Requirements
- Floodgate mod installed
- Geyser proxy configured
