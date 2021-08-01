Whenever asynchronous messaging is involved, there is the problem of timeouts. There has to be certain business logic in case a request is not answered within the expected time span.

The saga-lib ships with a default implementation of ```TimeoutManager```. The implementation is based on Java timers. If this is not sufficient a custom implementation can be specified when [[initializing|Initialize]] the library. A saga needs to implement the ```NeedTimeouts``` interface to get the timeout manager injected. When inheriting from ```AbstractSaga``` the timeout manager is already available and can be accessed by calling the ```requestTimeout()``` helper methods.

```java
@StartsSaga
public void orderProduct(final OrderRequest request) {
  // perform async product ordering [...]

  // request a 5 second timeout
  requestTimeout(5, TimeUnit.SECONDS);
}
```

The above example requests a 5 seconds timeout. There are multiple overloads of ```requestTimeout``` to save additional state with it that will be availalbe once the timeout is triggered.

To handle a timeout write a message handler that handles an object of type ```Timeout``` defined within the saga-lib.

```java
@EventHandler
public void handleTimeout(final Timeout timeout) {
  // called as timeout has expired
  // perform timeout error handling [...]
  // nothing to do anymore with this particular saga -> set saga finished
  setFinished()
}
```

A saga does need to be finished after a timeout (as shown in the example above). A possible other error
handling would be to retry the original operation a few times. In this case a custom retry counter could be added to the saga state and a new timeout being requested to start another waiting period.

It is important to notice that while saga is waiting for a timeout to expire the state calling thread is not blocked and free to perform other tasks. Only when a timeout is triggered the saga loads the original saga state and calls the timeout handler.

If the saga finishes before the timeout has expired the timeout will be cleared and the handler not be called.