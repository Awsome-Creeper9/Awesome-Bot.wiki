# Mute Command
## Description:
Timeout a user on a server.
## Syntax:
### /mute \<user\> [reason] [time]
- \<user\>: **Required**. The ``user`` value is the user to be muted.
- \[reason\]: *Optional*. The ``reason`` value is the reason for the mute.
- \[time\]: *Optional*. The ``time`` value is the length of the mute in hours (Max is 28 days. Default is 28 days).
## Additional Info:
- To use this command, both the bot and person executing the command need the Timeout Members permission.
- Members with Administrator permissions cannot be timed out.
- The user who gets muted will be able to see the reason for their timeout (if provided).