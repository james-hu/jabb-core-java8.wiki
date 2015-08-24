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
<dependency>
	<groupId>com.microsoft.azure</groupId>
	<artifactId>azure-storage</artifactId>
	<version>the version number</version>
</dependency>
```

## Usage - simple batch processing

### Step 1: Create `StreamDataSupplier`s

[[StreamDataSupplier]] is an abstraction of data stream - in this case the Event Hub. Each partition of Event Hub is a `StreamDataSupplier`. So for processing all the data in an Event Hub, you need to have multiple `StreamDataSupplier`s.

Creating `StreamDataSupplier`s for an Event Hub is simple, below is an example:

```java
List<StreamDataSupplierWithId<String>> suppliersWithId = 
    AzureEventHubUtility.createStreamDataSuppliers(
        "your_name_space.servicebus.windows.net",
        "ReceiveRule",
        "the_key",
        "event_hub_name",
        AzureEventHubUtility.DEFAULT_CONSUMER_GROUP,
        message -> {
            try {
                BytesMessage msg = (BytesMessage) message;
                byte[] bytes = new byte[(int)msg.getBodyLength()];
                msg.readBytes(bytes, (int)msg.getBodyLength());
                return new String(bytes, StandardCharsets.UTF_8);
            } catch (Exception e) {
                e.printStackTrace();
                return "<ERROR>";
            }
        });
```
The lambda block serves as a converter - to convert the event received as a JMSMessage object to any type you like - in this case it is a string.

The "id"s in `StreamDataSupplierWithId` objects created are the names of the partition, which normally are just "0", "1", "2", etc.

### Step 1: Start the `StreamDataSupplier`s and Specify ranges

Before processing, we need to specify the ranges of data that needs to be processed. The definition of a range can be one of these combinations:
* (null, null) - which means from the past to the future
* (23423432345, null) - which means from a specified offset (exclusive) to the future
* (null, 92837498787) - which means from the past to the specified offset (inclusive)
* (132343445, 345345345) - which means from a specified offset (exclusive) to another specified offset (inclusive)

Below is an example:

```java
List<StreamDataSupplierWithIdAndRange<String>> suppliersWithIdAndRange = suppliersWithId.stream()
    .map(s->{
        try {
            s.getSupplier().start();
            StreamDataSupplierWithIdAndRange<String> result = AttemptStrategy.create()
                .withStopStrategy(StopStrategies.stopAfterTotalAttempts(3))
                .retryIfException()
                .retryIfResult((StreamDataSupplierWithIdAndRange<String> r) -> r == null || r.getFromPosition() == null)
                .call(()->s.withRange(Instant.now().minus(Duration.ofMinutes(30)), null, Duration.ofSeconds(30)));
            return result;
        } catch (Exception e) {
            return null;
        }
    })
    .filter(s -> s != null)
    .collect(Collectors.toList());		
```

In this example, each of the suppliers are started first. You can only talk to the underlying Event Hub after the supplier has been started. 

`s.withRange(Instant.now().minus(Duration.ofMinutes(30)), null, Duration.ofSeconds(30))` creates a `StreamDataSupplierWithIdAndRange` object that has a range starting from the first offset enqueued after 30 minutes ago, and without an end. `Duration.ofSeconds(30)` is the time to wait for the Event Hub to respond to the query of the offset by enqueued time. The usage of `AtteamptStrategy` ensures that if there is any error, the query will be retried for at most 2 times.

The `withRange(...)` method of `StreamDataSupplierWithId` returns null in the case that there is no event within the range. That's why `.filter(s -> s != null)` is used.

If you can get start and end offsets from somewhere else, you can just use `withRange(String fromPosition, String toPosition)` directly.

### Step 3: Create a `SequentialTransactionsCoordinator`

We need something to coordinate all the transactions initiated from processor threads running in distributed computing nodes. This is what [[SequentialTransactionsCoordinator]]s do. [[AzureSequentialTransactionsCoordinator]] is perfect when you are consuming events from Event Hub. It uses a table in Azure table storage as the persistent storage.

```java
String connectionString = "your connection string";
CloudStorageAccount storageAccount = CloudStorageAccount.parse(connectionString);
SequentialTransactionsCoordinator txCoordinator = new AzureSequentialTransactionsCoordinator(storageAccount, "your desired table name");
```

### Step 4: Create a `TransactionalStreamDataBatchProcessing` 

First we need to define the options:

```java
TransactionalStreamDataBatchProcessing.Options options = 
	new TransactionalStreamDataBatchProcessing.Options()
	    .withInitialTransactionTimeoutDuration(Duration.ofMinutes(1))
	    .withMaxInProgressTransactions(10)
	    .withMaxRetringTransactions(10)
	    .withTransactionAcquisitionDelay(Duration.ofSeconds(30))
	    .withWaitStrategy(WaitStrategies.threadSleepStrategy());
```
* initialTransactionTimeoutDuration - the initial timeout duration for the transactions. It should be long enough to allow data items for a batch to be fetched, Otherwise the processors may not have a chance to renew the transaction timeout before the transaction times out.
* maxInProgressTransactions - maximum number of transactions allowed to be in progress at the same time
* maxRetringTransactions - among in progress transactions, the maximum number of retrying transactions allowed at the same time
* transactionAcquisitionDelay - time to wait before next try to get a batch of data items for processing when previously there was no data available for processing
* waitStrategy - the [WaitStrategy](Strategies-in-AttemptStrategy#waitstrategy) specifying how to wait for a specific time duration

If your application logic requires that at any time there can be only one batch in progress, you can set both `maxInProgressTransactions` and `maxRetringTransactions` to 1.

Then we just pass everything to the constructor of [[TransactionalStreamDataBatchProcessing]].

```java
TransactionalStreamDataBatchProcessing<String> processing = 
	new TransactionalStreamDataBatchProcessing<>(
		"TestProcessing", 	// ID, useful in logging
		options, 		// options we specified
		txCoordinator, 		// instance of SequentialTransactionsCoordinator
	    (context, data) -> doYourProcessing(context, data),		// the actual batch processing
	    3000, 			// the maximum size of a batch
	    Duration.ofSeconds(60), 	// time to wait for fetching all the event in a retrying batch
	    Duration.ofSeconds(5),	// time to wait for fetching all the event in a new batch
	    suppliersWithIdAndRange);	// the streams
```

### Step 5: Start the processing

Rather than maintaining its own thread pool, `TransactionalStreamDataBatchProcessing` leaves this to you. It just creates as many `Runnable`s as you like, then you can run them in whatever ways you desire.

```java
ExecutorService threadPool = Executors.newCachedThreadPool();
for (int i = 0; i < NUM_PROCESSORS; i ++){
    Runnable processor = processing.createProcessor(String.valueOf(i));
    threadPool.execute(processor);
}
processing.startAll();
```
After everything is ready, you call the `startAll()` method to tell all those `Runnable`s to start.

### Step 6: Monitor the processing status

Processing status can be queried by `getStatus()` method: 

```java
TransactionalStreamDataBatchProcessing.Status status = processing.getStatus();
```

### Step 7: Stop the processing

Just call the `stopAll()` method and the processing will be stopped gracefully:

```java
processing.stopAll();
threadPool.shutdown(); 
```
You can also use `stop(...)` and `pause(...)` methods to stop or pause individual processors.

Please note that once a processor is stopped, it will not be able to start again. So use `pause(...)` if there is possibility that the processor may need to be started again in the future.

## Usage - more flexible processing

If you want to have better control over the initialization and fetching of events in the batches, you may want to implement the `FlexibleBatchProcessor` interface and then construct a `TransactionalStreamDataBatchProcessing` with it.

For example, you code in `FlexibleBatchProcessor` can decide whether you want to fetch next event or not, and how long you want to wait for next event fetching to complete. 




