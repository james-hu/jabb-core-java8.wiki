`AzureSequentialTransactionsCoordinator` is an implementation of [[SequentialTransactionsCoordinator]] using Microsoft Azure Table Storage. It is good for production usage.

Only one table is needed. Name of the table can be specified as argument to the constructor. IDs of the transaction series are in the Partition Key, therefore number of series does not have impact on performance/scalability.

The only two factors we need to consider regarding performance/scalability are the number of processors and/or number of `startTransaction(...)` requests per second. However in reality both of them should not be too large. Processors should be more busy doing data processing rather than requesting transactions. 