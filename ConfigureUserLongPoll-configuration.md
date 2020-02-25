
# Optional
If you only need to process incoming messages.
``` C#
commands.ConfigureUserLongPoll(new UserLongPollConfiguration
{
    MessageType = MessageType.Received
});
```
If you only need to process sent messages.
``` C#
commands.ConfigureUserLongPoll(new UserLongPollConfiguration
{
    MessageType = MessageType.Sended
});
```
If you need to process all types of messages. **Not required**. **The default value is null**.
``` C#
commands.ConfigureUserLongPoll(new UserLongPollConfiguration
{
    MessageType = null
});
```

# Extended
``` C#
commands.ConfigureUserLongPoll(new UserLongPollConfiguration
{
    
});
```