# Command Logging

Monitor server command activity in Discord. For executing commands see [[execute commands on discord]]

## Configuration
```toml
[commands]
# Logging channel
commandLogChannel = "channel_id"
# Enable logging
logCommandsInConsole = true
# Include command blocks
logCommandBlockCommands = false
```

## Log Format
```toml
[messages]
commandExecutedInfoText = "%user% executed `%cmd%`"
```
**Output**: `PlayerName executed kick GrieferPlayer`

## Output Redirection
Route specific commands to different channels:
```toml
[[commands.logRedirectChannels]]
channel = "moderation_channel_id"
redirectPrefixes = ["ban ", "kick ", "mute "]

[[commands.logRedirectChannels]]
channel = "private_channel_id"
redirectPrefixes = ["w ", "msg ", "tell "]
```
**Note**: Include space after command name to avoid conflicts.

## Filtering
```toml
[commands]
# Exclude from logging
ignoredCommands = [
    "help",    # Reduce spam
    "me",      # Personal commands
    "list",    # Frequent checks
    "tps"      # Performance monitoring
]
```

**Note**: Include space after command name to avoid conflicts.

