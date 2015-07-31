It makes retrying the execution of a `Runnable` or `Callable` easier.

The code was based on [guava-retrying](https://github.com/rholder/guava-retrying) and the following enhancement had been made:
* It is now Java 8 native in terms of the usage of java.util.function.* and java.time.*
* There is now no separation of a builder and a retryer, every use case now starts with `new AttemptStrategy()` (See [[Constructing AttemptStrategy]])
* There are separate dedicated methods for `Runnable` and `Callable`
* More options for [[exception propagation|Exception propagation in AttemptStrategy]]
* More flexible (in the author's opinion at the time it was created)
* "Attempt" is a better name than "retry", "BackoffStrategy" is a better name than "WaitStrategy", and "WaitStrategy" is a better name than "BlockStrategy"

However, the design in guava-retrying one the separation of backoff strategy, stop strategy, and wait strategy is the foundation. It is a very good modeling of the problem domain.
