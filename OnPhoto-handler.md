# Basic usage
Triggers a photo and responds with the word "photo".
``` C#
commands.OnPhoto("photo");
```
Triggers a photo and and sends randomly from the array word.
``` C#
commands.OnPhoto("it`s photo", "nice photo!", "amazing photo!");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnPhoto(async (api, message, token) =>
{
    // your logic
});
```