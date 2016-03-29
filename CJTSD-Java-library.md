# Compact JSON Time Series Data library for Java

This is the Java library for handling [Compact JSON Time Series Data (CJTSD)](https://github.com/james-hu/cjtsd-js/wiki/Compact-JSON-Time-Series-Data) data in Java 8 environment.

The Javascript library can be found [here](https://github.com/james-hu/cjtsd-js).

## Dependency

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

## Example - server side
```java
import net.sf.jabb.cjtsd.CJTSD;
import com.fasterxml.jackson.databind.ObjectMapper;

LocalDateTime start = LocalDateTime.now();
Duration duration = Duration.ofMinutes(30);
CJTSD cjtsd = CJTSD.builder().setUnit(ChronoUnit.MINUTES)
	.add(start.plus(duration), duration)
	.addCount(10L)
	.add(start.plus(duration).plus(duration), duration)
	.addCount(20L)
	.add(start.plus(duration).plus(duration).plus(duration), duration)
	.addCount(30L)
	.build();

ObjectMapper mapper = new ObjectMapper();  // you can use other JSON libraries as well
String json = mapper.writeValueAsString(cjtsd)
```
## Example - client side
```java
import net.sf.jabb.cjtsd.CJTSD;
import com.fasterxml.jackson.databind.ObjectMapper;

ObjectMapper mapper = new ObjectMapper();  // you can use other JSON libraries as well
List<CJTSD.Entry> list = mapper.readValue(cjtsdJsonString, CJTSD.class).toList();
```