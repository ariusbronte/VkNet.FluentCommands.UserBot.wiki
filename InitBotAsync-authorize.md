# Basic usage
``` C#
await commands.InitBotAsync("login", "very hard password");
```

# Extended
``` C#
await commands.InitBotAsync(new ApiAuthParams
{
    Login = "login",
    Password = "very hard password",
    TwoFactorAuthorization = () =>
    {
        Console.WriteLine("Enter Code:");
        return Console.ReadLine();
    }
});
```