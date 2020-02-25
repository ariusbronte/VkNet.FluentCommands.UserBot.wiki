# Basic usage
Triggers a voice and responds with the word "voice".
``` C#
commands.OnVoice("voice");
```
Triggers a voice and and sends randomly from the array word.
``` C#
commands.OnVoice("sounds great", "pleasant voice!");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnVoice(async (api, message, token) =>
{
    // your logic
});
```