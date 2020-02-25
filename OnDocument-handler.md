# Basic usage
Triggers a document and responds with the word "document".
``` C#
commands.OnDocument("document");
```
Triggers a document and and sends randomly from the array word.
``` C#
commands.OnDocument("thank", "the best doc!");
```

# Extended
You can set your own trigger processing logic.
``` C#
commands.OnDocument(async (api, message, token) =>
{
    // your logic
});
```