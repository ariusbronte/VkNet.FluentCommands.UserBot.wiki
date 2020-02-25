# Basic usage
Trigerred at the word "ping" and replies with the word "pong".
``` C#
commands.OnReply("^ping$", "pong");
``` 
Trigerred at the word "ping" and sends randomly from the array word.
``` C#
commands.OnReply("^ping$", new[] {"pong1", "pong2", "pong3"});
```
_*applies to all triggers._

Triggered on all incoming reply messages or if no command is found. **Is not required**.
``` C#
commands.OnReply("reply command not found");
// or
commands.OnReply(new[] {"reply command not found", "what?", "use help command!"});
```

# Options
You can set regex options.
``` C#
commands.OnReply(("^pInG$", RegexOptions.IgnoreCase), "pong");
```
You can configure the logic for a specific conversation.
``` C#
commands.OnReply((2_000_000_000 + 1, "^ping$"), "pong for 1");
commands.OnReply((2_000_000_000 + 2, "^ping$"), "pong for 2");
commands.OnReply((2_000_000_000 + 3, "^pong$"), "ping");
```
You can combine all options.
``` C#
commands.OnReply((2_000_000_000 + 1, "^ping$", RegexOptions.IgnoreCase), "pong");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnReply("^ping$", async (api, message, token) =>
{
    await api.Messages.SendAsync(new MessagesSendParams
    {
        PeerId = message.Message.PeerId.Value,
        Message = "pong",
        RandomId = random.Next(int.MinValue, int.MaxValue)
    });
});
```
_*applies to all triggers._