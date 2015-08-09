## StopStrategy
The interface is defined in [StopStrategy.java](https://github.com/james-hu/jabb-core-java8/blob/master/src/main/java/net/sf/jabb/util/attempt/StopStrategy.java), and `StopStrategies` provides several ready to use implementations.

There can be only one stop strategy defined for an instance of AttemptStrategy. `withStopStrategy(...)` method can be called only once to set the stop strategy. `overrideStopStrategy(...)` method can be called any number of times.

## BackoffStrategy
The interface is defined in [BackoffStrategy.java](https://github.com/james-hu/jabb-core/blob/master/src/main/java/net/sf/jabb/util/parallel/BackoffStrategy.java), and `BackoffStrategies` provides several ready to use implementations.

There can be only one backoff strategy defined for an instance of AttemptStrategy. `withBackoffStrategy(...)` method can be called only once to set the backoff strategy. `overrideBackoffStrategy(...)` method can be called any number of times.

## WaitStrategy
The interface is defined in [WaitStrategy.java](https://github.com/james-hu/jabb-core/blob/master/src/main/java/net/sf/jabb/util/parallel/WaitStrategy.java). `WaitStrategies` provides three ready to use implementations, they use `sleep(...)` methods of `Thread`, `Strand`, and `Fiber` respectively.

There can be only one wait strategy defined for an instance of AttemptStrategy. `withWaitStrategy(...)` method can be called only once to set the wait strategy. `overrideWaitStrategy(...)` method can be called any number of times.

## Predicate on exceptions
There can be none or many predicates on exception to decide whether next attempt needs to be performed. If there are more than one of them, they will be or-ed.

The following methods can be used to add a predicate on exception:
```java
retryIfAttemptHasException(Predicate<Attempt<Void>> exceptionPredicate)
retryIfException(Predicate<Exception> exceptionPredicate)
retryIfException(Class<? extends Exception> exceptionClass)
retryIfException(Class<E> exceptionClass, Predicate<E> exceptionPredicate)
retryIfRuntimeException()
retryIfException()
```

## Predicate on returned value
There can be none or many predicates on the returned value to decide whether next attempt needs to be performed. If there are more than one of them, they will be or-ed.

The following methods can be used to add a predicate on returned value:
```java
retryIfAttemptHasResult(Predicate<Attempt<R>> resultPredicate)
retryIfResult(Predicate<R> resultPredicate)
retryIfResultEquals(R resultValue)
retryIfResultIsNull()
```