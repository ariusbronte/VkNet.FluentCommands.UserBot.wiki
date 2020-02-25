# Basic usage
Triggers a audio and responds with the word "audio".
``` C#
commands.OnAudio("audio");
```
Triggers a photo and and sends randomly from the array word.
``` C#
commands.OnAudio("it`s audio", "nice audio!", "amazing audio!");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnAudio(async (api, message, token) =>
{
    // your logic
});
```