Welcome to the Javacord wiki!

Javacord is a multithreaded but simple to use [discord](https://discordapp.com/) java api.
You can use it to login with a discord account and to do (nearly) everything you can do with your client, too.

## Download
If you use maven you only have to add
```xml
<repository>
  <id>javacord-repo</id>
  <url>http://repo.bastian-oppermann.de</url>
</repository>
...
<dependency>
  <groupId>de.btobastian.javacord</groupId>
  <artifactId>javacord</artifactId>
  <version>%VERSION%</version>
</dependency>
```
to your pom.xml and replace `%VERSION%` with the version you want to use. Take a look at the [README.md](https://github.com/BtoBastian/Javacord/blob/master/README.md) file to see the latest version.

If you don't use maven you can download the latest jar-file here: [Jenkins](http://ci.ketrwu.de/job/Javacord/lastSuccessfulBuild/).

## JavaDocs
The latest JavaDocs can be found here: [JavaDocs](http://ci.ketrwu.de/job/Javacord/javadoc/).

## Setup
If you never used maven before you should take a look at the setup tutorial:
* [Eclipse Setup](https://github.com/BtoBastian/Javacord/wiki/How-to-setup-(Eclipse-and-Maven))
* [IntelliJ Setup](https://github.com/BtoBastian/Javacord/wiki/How-to-setup-(IntelliJ-and-Maven))

## Getting started

* [Logging in](https://github.com/BtoBastian/Javacord/wiki/Logging-in)
* [Registering listeners](https://github.com/BtoBastian/Javacord/wiki/Registering-listeners)
* [Using Futures and Callbacks](https://github.com/BtoBastian/Javacord/wiki/Using-Futures-and-Callbacks)

## Examples

A list with examples can be found here: [Examples](https://github.com/BtoBastian/Javacord/wiki/Examples)