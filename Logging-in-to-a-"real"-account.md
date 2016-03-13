## Geting an instance
There are serveral ways to log into your account.
First of all you need a `DiscordApi` instance.
There are two ways getting an instance:
```java
DiscordAPI api = Javacord.getApi("your@mail.com", "yourPassword");
```
or
```java
DiscordAPI api = Javacord.getApi();
api.setEmail("your@mail.com");
api.setPassword("yourPassword");
```
>**Note:** Discord blocks to many connections within a short time. You can prevent these if you store the token received after connecting using `String token = api.getToken()` and set it before connecting using `api.setToken(token);`. The lib will request a new token if the provided token is invalid (or expired).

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