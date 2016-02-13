## Creating a ping-pong bot
```java
package <package>;

import com.google.common.util.concurrent.FutureCallback;
import de.btobastian.javacord.entities.message.Message;
import de.btobastian.javacord.listener.message.MessageCreateListener;

/**
 * A simple ping-pong bot.
 */
public class MyPingPongBot {

    public MyPingPongBot(String email, String password) {
        DiscordAPI api = Javacord.getApi(email, password);
        // connect
        api.connect(new FutureCallback<DiscordAPI>() {
            @Override
            public void onSuccess(DiscordAPI api) {
                // register listener
                api.registerListener(new MessageCreateListener() {
                    @Override
                    public void onMessageCreate(DiscordAPI api, Message message) {
                        // check the content of the message
                        if (message.getContent().equalsIgnoreCase("ping")) {
                            // reply to the message
                            message.reply("pong");
                        }
                    }
                });
            }

            @Override
            public void onFailure(Throwable t) {
                t.printStackTrace();
            }
        });
    }

}
```
## Creating a new server and get an invite
```java
package <package>;

import com.google.common.util.concurrent.FutureCallback;
import de.btobastian.javacord.entities.Channel;
import de.btobastian.javacord.entities.Server;
import de.btobastian.javacord.entities.message.Message;
import de.btobastian.javacord.listener.message.MessageCreateListener;

import java.awt.image.BufferedImage;
import java.util.concurrent.ExecutionException;

/*
 * A simple bot to demonstrate server and invite creations
 */
public class MyServerCreatorBot {

    public MyServerCreatorBot(String email, String password) {
        DiscordAPI api = Javacord.getApi(email, password);
        // connect
        api.connect(new FutureCallback<DiscordAPI>() {
            @Override
            public void onSuccess(DiscordAPI api) {
                // register listener
                api.registerListener(new MessageCreateListener() {
                    @Override
                    public void onMessageCreate(DiscordAPI api, Message message) {
                        // check the content of the message
                        if (message.getContent().equalsIgnoreCase("+createServer")) {
                            Server server;
                            try {
                                // gets the avatar of the message author
                                BufferedImage icon = message.getAuthor().getAvatar().get();
                                // creates a new server with the author's avatar as icon
                                server = api.createServer(message.getAuthor().getName() + "'s server", icon).get();
                            } catch (InterruptedException | ExecutionException e) {
                                message.reply("Server creation failed: " + e.getMessage());
                                e.printStackTrace();
                                return;
                            }
                            // gets a channel of the server (new servers only have one channel)
                            Channel channel = server.getChannels().iterator().next();
                            String inviteCode;
                            try {
                                // creates an invite code
                                inviteCode = channel.getInviteBuilder().setMaxUses(1).setMaxAge(60 * 10).create().get();
                            } catch (InterruptedException | ExecutionException e) {
                                message.reply("Server created but invite creation failed: " + e.getMessage());
                                e.printStackTrace();
                                return;
                            }
                            // sends the invite code for the server
                            message.reply("https://discord.gg/" + inviteCode);
                        }
                    }
                });
            }

            @Override
            public void onFailure(Throwable t) {
                t.printStackTrace();
            }
        });
    }

}
```