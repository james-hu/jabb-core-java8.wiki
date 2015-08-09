## Exceptions
Besides exceptions (checked and/or unchecked) that can be thrown from inside the `Runnable`, `Callable`, or lambda expression, there are also several types of `AttemptException` that can be thrown by AttemptStrategy itself.

`AttemptException` is a checked exception, and has the following subclasses:
* `TooManyAttemptsException` - It occurs when the `StopStrategy` decides that no more attempt is allowed. Usually that means either the maximum number of allowed attempts reached, or the maximum length of time allowed for all attempts exceeded.
* `InterruptedBeforeAttemptException` - It occurs when an interruption happened after an attempt and before the next one. Usually that means an `InterruptedException` occurred between two attempts.

## xxxThrowingAll(...) throws AttemptException, Exception
Sometimes you want to have all kinds of exceptions handled separately, in that case, you can use any of these methods to invoke the `Runnable`, `Callable`, or lambda expression:
```java
public void runThrowingAll(RunnableThrowsExceptions runnable) 
                                   throws AttemptException, Exception
public <R> R callThrowingAll(Callable<R> callable) 
                                   throws AttemptException, Exception
```

## xxxThrowingSuppressed(...) throws Exception
Sometimes you want to have `AttemptException` exceptions embedded/suppressed inside the original exceptions thrown from the invoked operations, in that case, you can use any of these methods:
```java
public void runThrowingSuppressed(RunnableThrowsExceptions runnable) 
                                    throws Exception
public <R> R callThrowingSuppressed(Callable<R> callable) 
                                    throws Exception
```

If you use these methods, when any `AttemptException` happens, rather than throwing itself, it will be added as a suppressed exception of the exception happened during last attempt. And the exception happened during last attempt will be thrown.

## xxxThrowingAttempt(...) throws AttemptException
In the case that there is no check exception thrown from inside the invoked operation, you can also use this method:
```java
public void runThrowingAttempt(Runnable runnable) 
                                    throws AttemptException
```

## run(...) and call(...)
Besides those methods, there is also a `run(...)` method which is a synonym of `runThrowingSuppressed(...)`, and a `call(...)` method which is a synonym of `callThrowingSuppressed(...)` if there is no retry condition defined on the returned value or a synonym of `callThrowingAll(...)` if there is at least one retry condition defined on the returned value.

## To convert all to unchecked
If you don't like to see checked exceptions, you can try to use ```ExceptionUncheckUtility``` to achieve that.

