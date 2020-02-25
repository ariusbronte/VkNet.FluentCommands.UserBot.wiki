# Basic usage
Triggers on a sticker with ID 163 and responds with the word "orejas".
``` C#
commands.OnSticker(163, "orejas");
``` 
Triggers on a sticker with ID 163 and sends randomly from the array word.
``` C#
commands.OnSticker(163, new[] {"orejas", "sticker", "triggered"});
```
_*applies to all triggers._

Triggered on all incoming messages or if no command is found. **Is not required**.
``` C#
commands.OnSticker("sticker triggered");
// or
commands.OnSticker(new[] {"it`s sticker!", "sticker triggered"});
```

# Options
You can configure the logic for a specific conversation.
``` C#
commands.OnSticker((2_000_000_000 + 1, 163), "orejas");
commands.OnSticker((2_000_000_000 + 2, 163), "rightfully");
commands.OnSticker((2_000_000_000 + 3, 63), "ha-ha like!");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnSticker(163, async (api, message, token) =>
{
    await api.Messages.SendStickerAsync(new MessagesSendStickerParams
    {
        PeerId = message.PeerId.Value,
        StickerId = 163U,
        RandomId = random.Next(int.MinValue, int.MaxValue)
    });
});
```
_*applies to all triggers._