## Attempt
Attempt is a value object containing information about an attempt. 

If an attempt has a returned value, an instance of Attempt<R> is created, <R> is the type of the returned value.

If an attempt does not have a returned value - either because the attempt does not return a value or because an exception happened, an instance of Attempt<Void> is created.

## AttemptListener

After an attempt was made, the `onAttempted(...)` methods of all registered `AttemptListener`s will be invoked.

`hasResult()` and `hasException()` methods can be used to determine whether the attempt has a result or an exception.