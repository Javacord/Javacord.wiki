## Geting an instance for a "real" account.
There are serveral ways to log into your account.
First of all you need a `DiscordApi` instance.
There are two ways getting an instance:
```java
DiscordAPI api = Javacord.getApi("your@mail.com", "yourPassword");
// optional:
api.setToken("yourToken", false); // false means it's no bot
```
or
```java
DiscordAPI api = Javacord.getApi();
api.setEmail("your@mail.com");
api.setPassword("yourPassword");
// optional:
api.setToken("yourToken", false); // false means it's no bot
```
>**Note:** Discord blocks to many connections within a short time. You can prevent these if you store the token received after connecting using `String token = api.getToken()` and set it before connecting using `api.setToken(token);`. The lib will request a new token if the provided token is invalid (or expired). If you provide a valid token you don't even need email and password.

## Getting an instance for a bot account
Bot accounts are very similar to normal accounts but they only have a token and no email or password. This means the only way connecting to a bot account is using the token:
```java
DiscordAPI api = Javacord.getApi("yourToken", true); // true means it's a bot
```
or
```java
DiscordAPI api = Javacord.getApi();
api.setToken("yourToken", true);
```

## Connecting
Now you have to connect to your account. There are two ways of connecting:
### Blocking
```java
api.connectBlocking();
// do what you want now
```
This will block the thread till the ready-packet is received or an exception is thrown. It's the easier method but it's recommended to use the non-blocking version.
### Non-Blocking
```java
api.connect(new FutureCallback<DiscordAPI>() {
  @Override
  public void onSuccess(final DiscordAPI api) {
    // do what you want now
  }

  @Override
  public void onFailure(Throwable t) {
    // login failed
    t.printStackTrace();
  }
});
```
The non-blocking version is the recommended one. It won't block the thread but informs you when the bot is connected.
>**Note:** It's possible to register listeners without being connected, but it's recommended to do all these things after connecting

## Next Part
[**Registering listeners**](https://github.com/BtoBastian/Javacord/wiki/Registering-listeners)