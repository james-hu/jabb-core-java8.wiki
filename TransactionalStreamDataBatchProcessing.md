This is a class built on top of [[SequentialTransactionsCoordinator]] and [[StreamDataSupplier]]. The purpose of this class is to create [something equivalent to .Net EventProcessorHost in the Java world](Java equivalent of EventProcessorHost for processing events in Azure Event Hub). 

It is actually more than that. 
* It is flexible, it supports variable batch size and allows event receive/fetch time out to be controlled directly by code.
* It is generic, by implementing interfaces, it should be able to support event queues like AWS Kinesis and Apache Kafka.
* It has a more generalized model. Rather than requiring one check point and one in-progress batch per stream/partition, `TransactionalStreamDataBatchProcessing` allows you to have multiple batches being processed by different threads/computers at the same time. 