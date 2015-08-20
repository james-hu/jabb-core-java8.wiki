## Background
There are occasions that we want to consume or process a series of data items/messages/events. When the number of data items/messages/events gets bigger, we have to process then in small chunks/batches, and the possibility of processing failure increases. Therefore, we need to have a mechanism to ensure that:
* We should be able to divide the data stream into smaller batches
* Each data item in the stream must be included in one and only one batch
* Multiple threads/servers should be able to work on different batches on the same data stream at the same time
* Batch processing should be transactional, allowing the processing to start, abort, finish, and time out. All data items in a batch will always be in the same batch and will always have the same transactions state (started/in-progress/aborted/timed-out/finished)
* Failed batches will be retried
* States of the past transactional batches should be query-able

## Concepts
The diagram below shows the basic concepts:

![Sequential Transactions](https://raw.githubusercontent.com/wiki/james-hu/jabb-core-java8/img/seqtx_concepts.png)

Data items in the stream are allocated to 6 batches/transactions, they are numbered from #132 to #137. They are called **SequentialTransaction**s because they form a sequence without any gap in it and their order never change. Transactions don't need to cover the same number of data items. For example #136 has more data items than others. 

Once created, the start and end position of a transaction cannot change. There is an exception, for the last transaction, it can be created with an open end position. The end position of the last transaction can be changed from open to a specific position, however once it has been done the end position cannot be changed back to open again. 

New transactions are always created after the last one. When the last transaction has an open end position, no new transaction can be created because there is no way to determine the start position of the new transaction.

