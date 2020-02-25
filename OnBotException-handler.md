# Basic usage
``` C#
commands.OnBotException(async (api, message, e, token) =>
{
    await api.Messages.SendAsync(new MessagesSendParams
    {
        PeerId = message.PeerId.Value,
        Message = "Why did you break the bot?",
        RandomId = random.Next(int.MinValue, int.MaxValue)
    });
});
```