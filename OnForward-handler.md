# Basic usage
Trigerred at the word "ping" and replies with the word "pong".
``` C#
commands.OnForward("^ping$", "pong");
``` 
Trigerred at the word "ping" and sends randomly from the array word.
``` C#
commands.OnForward("^ping$", new[] {"pong1", "pong2", "pong3"});
```
_*applies to all triggers._

Triggered on all incoming messages or if no command is found. **Is not required**.
``` C#
commands.OnForward("command not found");
// or
commands.OnForward("forward command not found", "what?", "use help command!");
```

# Options
You can set regex options.
``` C#
commands.OnForward(("^pInG$", RegexOptions.IgnoreCase), "pong");
```
You can configure the logic for a specific conversation.
``` C#
commands.OnForward((2_000_000_000 + 1, "^ping$"), "pong for 1");
commands.OnForward((2_000_000_000 + 2, "^ping$"), "pong for 2");
commands.OnForward((2_000_000_000 + 3, "^pong$"), "ping");
```
You can combine all options.
``` C#
commands.OnForward((2_000_000_000 + 1, "^ping$", RegexOptions.IgnoreCase), "pong");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnForward("^ping$", async (api, message, token) =>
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