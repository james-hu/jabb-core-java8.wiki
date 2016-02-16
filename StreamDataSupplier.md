`StreamDataSupplier` interface is an abstraction of data stream infrastructure such as Azure Event Hub, AWS Kinesis, Kafka, etc. It is designed to be used together with [[SequentialTransactionsCoordinator]].

[[EventHubQpidStreamDataSupplier]] is an implementation for accessing data in Azure EventHub through Qpid/JMS/AMQP.

`KafkaStreamDataSupplier` is an implementation for accessing data in Apache Kafka.

`KinesisStreamDataSupplier` is an implementation for accessing data in AWS Kinesis.

`MockedStreamDataSupplier` is an implementation that can generate JSON string for testing purpose.