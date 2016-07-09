### How to login in client
```cs
HitBoxClient client = new HitBoxClient("key", "secret");
client.LoggedIn += (s, e) =>
{
    if(e.State == LoginEventArgs.States.OK)
        Debug.WriteLine("Logged in!");
};
client.Login();
```

### How to start viewing a specific channel
```cs
HitBoxLivestreamViewer viewer = client.CreateLivestreamViewer("channel");
viewer.Watch();
```

### How to connect to chat
```cs
HitBoxChat chat = client.CreateChat();
chat.Connected += (s, e) =>
{
    chat.Login("channel");
};
chat.Connect();
```