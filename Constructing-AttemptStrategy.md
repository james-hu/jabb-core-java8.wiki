AttemptStrategy can be instantiated by either `new AttemptStrategy(...)` or `AttemptStrategy.create(...)` depending on your taste.

Constructor methods without argument allows you to create a "blank" attempt strategy. The following two lines of code have the same effect:
```java
  AttemptStrategy strategyOne = new AttemptStrategy();
  AttemptStrategy strategyTwo = AttemptStrategy.create();
```

Constructor methods with an argument allows you to create a new instance by copying configurations from another already configured instance. For example, you can have an instance of AttemptStrategy defined as a template, then create AttemptStrategy instances based on that template, and change their behaviours to suit different needs:

```java
public void test() throws Exception{
	AttemptStrategy attemptStrategyTemplate = new AttemptStrategy()
		.withBackoffStrategy(BackoffStrategies.fixedBackoff(1, TimeUnit.MINUTES))
		.withStopStrategy(StopStrategies.stopAfterTotalAttempts(10));
	performOperation1(attemptStrategyTemplate);
	Integer result = performOperation2(attemptStrategyTemplate);
}

protected void performOperation1(AttemptStrategy attemptStrategy) throws Exception{
	new AttemptStrategy(attemptStrategy)
		.overrideBackoffStrategy(BackoffStrategies.noBackoff())
		.retryIfException(IllegalStateException.class)
		.run(()->operation1());
}

protected Integer performOperation2(AttemptStrategy attemptStrategy) throws Exception{
	return new AttemptStrategy(attemptStrategy)
		.retryIfResultEquals(Integer.valueOf(-1))
		.call(()->operation2());
}

```
`BackoffStrategies` is in jabb-core which is a dependency of jabb-core-java8 so that it can be used in legacy Java 6 projects. That's why `TimeUnit` rather than `Duration` is used in the code shown above.
