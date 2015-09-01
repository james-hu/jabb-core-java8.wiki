This is an abstraction of queues holding tasks that,
* should only be executed after a specified time
* should not be executed if its predecessor task has not been successfully executed
* can be kept in the queue for unlimited time
* can be executed by only one processor at a time and if the processor is not able to finish execution within a time limit the task will be available for others to execute again

Currently there is an implementation of the ```ScheduledTaskQueues``` interface using Azure table storage: [[[AzureScheduledTaskQueues]]]

