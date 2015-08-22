## Background

When I started to use Event Hub, I searched for Java equivalent of EventProcessorHost which is a .NET component for processing events in Event Hub. However I found nothing. I ended up writing my own. And now the work is done.

## Dependency

The artifact is available from [Maven Central](http://search.maven.org/#search|ga|1|jabb-core-java8). You just need to add the following to your pom.xml or something similar to your build.gradle:

```xml
<dependency>
    <groupId>net.sf.jabb</groupId>
    <artifactId>jabb-core-java8</artifactId>
    <version>the version number</version>
</dependency>
<dependency>
	<groupId>org.apache.qpid</groupId>
	<artifactId>qpid-amqp-1-0-client-jms</artifactId>
	<version>the version number</version>
</dependency>
<dependency>
	<groupId>org.apache.qpid</groupId>
	<artifactId>qpid-jms-client</artifactId>
	<version>the version number</version>
</dependency>
```

