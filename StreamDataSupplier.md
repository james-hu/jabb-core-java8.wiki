`StreamDataSupplier` interface is an abstraction of data stream infrastructure such as Azure Event Hub, AWS Kinesis, Kafka, etc. It is designed to be used together with [[SequentialTransactionsCoordinator]].

[[EventHubQpidStreamDataSupplier]] is an implementation for accessing data in EventHub through Qpid/JMS/AMQP.

`MockedStreamDataSupplier` is an implementation that can generate JSON string for testing purpose.