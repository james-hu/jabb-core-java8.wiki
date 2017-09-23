This is the Java library for generating and handling [Compact JSON Time Series Data (CJTSD)](https://github.com/james-hu/cjtsd-js/wiki/Compact-JSON-Time-Series-Data) data in either client or server environment.

There are CJTSD libraries for other programming languages:
* Javascript - [cjtsd-js](https://github.com/james-hu/cjtsd-js)
* C#/.Net - [CJTSD.Net](https://github.com/james-hu/cjtsd-net)

# Usage

Latest version of this library ([in jabb-core-java8](https://github.com/james-hu/jabb-core-java8)) can be found in [Maven Central Repository](http://search.maven.org/#search%7Cga%7C1%7Cjabb-core-java8).

Dependencies can be added to pom.xml if you are using Maven:
```xml
<dependency>
	<groupId>net.sf.jabb</groupId>
	<artifactId>jabb-core-java8</artifactId>
	<version>the_latest_version_number_here</version>
</dependency>
<dependency>
	<groupId>it.unimi.dsi</groupId>
	<artifactId>fastutil</artifactId>
	<version>6.5.7</version>
</dependency>
```

Below is an example showing how to generate CJTSD on server side:
```java
import net.sf.jabb.cjtsd.CJTSD;
import com.fasterxml.jackson.databind.ObjectMapper;

LocalDateTime start = LocalDateTime.now();
Duration duration = Duration.ofMinutes(30);
CJTSD cjtsd = CJTSD.builder().setUnit(ChronoUnit.MINUTES)
	.add(start, duration)
	.addCount(10L)
	.add(start.plus(duration), duration)
	.addCount(20L)
	.add(start.plus(duration).plus(duration), duration)
	.addCount(30L)
	.build();

ObjectMapper mapper = new ObjectMapper();  // you can use other JSON libraries as well
String json = mapper.writeValueAsString(cjtsd)
```

Below is an example showing how to handle CJTSD on client side:
```java
import net.sf.jabb.cjtsd.CJTSD;
import com.fasterxml.jackson.databind.ObjectMapper;

ObjectMapper mapper = new ObjectMapper();  // you can use other JSON libraries as well
List<CJTSD.Entry> list = mapper.readValue(cjtsdJsonString, CJTSD.class).toList();
```