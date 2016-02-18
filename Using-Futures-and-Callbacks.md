Due to the nature of multithreading it's sometimes impossible to have normal return types. Every method which would block the main thread returns a [Future](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Future.html) object and has an optional [callback](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/util/concurrent/FutureCallback.html) paramater.
## Futures
```java
Future<Server> future = api.createServer("My awesome server");
try {
  server = future.get();
} catch (InterruptedException | ExecutionException e) {
  System.out.println("Server creation failed!");
  e.printStackTrace();
  return;
}
System.out.println("Server " + server.getName() + " with id " + server.getId() + " created!");
```
The example above would create a new server with the name "My awesome server".
>**Note:** [#get()](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/Future.html#get()) is blocking. 

## Callbacks
```java
api.createServer("My awesome server", new FutureCallback<Server>() {
  @Override
  public void onSuccess(Server server) {
    System.out.println("Server " + server.getName() + " with id " + server.getId() + " created!");
  }

  @Override
  public void onFailure(Throwable t) {
    System.out.println("Server creation failed!");
    t.printStackTrace();
  }
});
```
[Callbacks](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/util/concurrent/FutureCallback.html) are interfaces like listeners and the usage is simmilar, too. The advantage of callbacks is that they inform you when the request is ready. They won't block the main thread.
>**Note:** Sometimes you don't care about the result, e.g. if you want to send a message. In this case you can ignore the returned fututre.

## Next Part
There's no next part atm, but take a look at the [**Examples**](https://github.com/BtoBastian/Javacord/wiki/Examples).