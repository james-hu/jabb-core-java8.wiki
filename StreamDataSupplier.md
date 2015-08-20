`StreamDataSupplier` interface is an abstraction of data stream infrastructure such as Azure Event Hub, AWS Kinesis, Kafka, etc. It is designed to be used together with [[SequentialTransactionsCoordinator]].

Currently there is only one implementation: [[EventHubQpidStreamDataSupplier]]