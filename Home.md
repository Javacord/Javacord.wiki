![](http://bastian-oppermann.de/javacord3_banner.png)

## Introduction

Welcome to the Javacord wiki! You can find all important topics on the right side.

## Download
The recommended way to "download" Javacord is to use a build manager like Maven.

**Javacord Dependency**
```xml
<dependency>
    <groupId>org.javacord</groupId>
    <artifactId>javacord</artifactId>
    <version>3.0.0</version>
</dependency>
```
**Optional Logger Dependency**
```xml
<!-- Any SLF4J comaptible logging framework. logback-classic is recommended -->
<dependency>
  <groupId>ch.qos.logback</groupId>
  <artifactId>logback-classic</artifactId>
  <version>1.2.3</version>
</dependency>
```

If you are not familiar with Maven, you can take a look at the beginner setup guides or download the shaded jar directly from [Jenkins](http://ci.ketrwu.de/job/Javacord/branch/master/lastSuccessfulBuild/).
* Setup Guide: [IntelliJ + Maven](How-to-setup-(IntelliJ-and-Maven))
* Setup Guide: [Eclipse + Maven](How-to-setup-(Eclipse-and-Maven))

## Examples

There's an example bot written with Javacord: [Javacord Example Bot](https://github.com/BtoBastian/JavacordExampleBot)