# Basic usage
Triggers a poll and responds with the word "poll".
``` C#
commands.OnPoll("poll");
```
Triggers a voice and and sends randomly from the array word.
``` C#
commands.OnPoll("it`s poll", "great poll!");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnPoll(async (api, message, token) =>
{
    // your logic
});
```