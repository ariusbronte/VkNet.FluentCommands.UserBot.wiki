# Basic usage
Triggers a video and responds with the word "video".
``` C#
commands.OnVideo("video");
```
Triggers a photo and and sends randomly from the array word.
``` C#
commands.OnVideo("it`s video", "nice video!", "amazing video!");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnVideo(async (api, message, token) =>
{
    // your logic
});
```