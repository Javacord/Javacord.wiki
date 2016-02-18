Listeners are interfaces which need to be registered. For example you need a listener to listen to message creations. A list with all listeners can be found in the [JavaDocs](http://ci.ketrwu.de/job/Javacord/javadoc/de/btobastian/javacord/listener/Listener.html).
There are two ways implementing listeners:
## Anonymous classes
```java
api.registerListener(new MessageCreateListener() {
  @Override
  public void onMessageCreate(DiscordAPI api, Message message) {
    System.out.println(message.getAuthor().getName() + ": " + message.getContent());
  }
});
```
[Anonymous classes](https://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html) are good for small things but for larger code blocks it's better to create a class for them.
## Create new classes
```java
public class MyMessageListener implements MessageCreateListener {

  @Override
  public void onMessageCreate(DiscordAPI api, Message message) {
    System.out.println(message.getAuthor().getName() + ": " + message.getContent());
  }
}
```
```java
MyMessageListener myListener = new MyMessageListener();
api.registerListener(myListener);
```
It's also recommended to create new classes for your listener if you want to group some listeners, e.g. every listener which is related to messages:
```java
public class MyMessageListener implements MessageCreateListener, MessageEditListener, MessageDeleteListener {

    @Override
    public void onMessageCreate(DiscordAPI api, Message message) {
        System.out.println(message.getAuthor().getName() + ": " + message.getContent());
    }

    @Override
    public void onMessageDelete(DiscordAPI api, Message message) {
        System.out.println("Message from " +  message.getAuthor().getName() + " was deleted!");
    }

    @Override
    public void onMessageEdit(DiscordAPI api, Message message, String oldContent) {
        System.out.println("Message from " + message.getAuthor().getName() + " was edited!");
    }
    
}
```
```java
MyMessageListener myListener = new MyMessageListener();
api.registerListener(myListener);
```
## Next Part
[**Using Futures and Callbacks**](https://github.com/BtoBastian/Javacord/wiki/Using-Futures-and-Callbacks)
