There can be multiple sagas handling one and the same message. Consider the following use case: There
is a super class named _OrderRequest_ with several inheritors like _CancelOrder_, _SubmitOrder_, ...

With the saga-lib one can write a saga that is triggered by either the concrete class or a base class or an interface. This allows it to have seperate logic triggered based on the same message. If there are multiple sagas all matching the same input, every one after the other will be called.

Lets write two saga handlers, one for the base class one for the concrete implementation.

```java
public class AccountChecker : AbstractSingleEventSaga {
  private final AccountService accountService;

  @Inject
  public AccountChecker(final AccountService accountService) {
    this.accountService = accountService;
  }

  public void checkAccountExists(final OrderRequest orderRequest) {
    if (!accountService.doesAccountExist(orderRequest.getAccountId())) {
      context().stopDispatchingCurrentMessageToHandlers();
    }
  }
}
```