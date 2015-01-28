Modules are called before and after a message has been handled as well as in error cases. This allows a module to prepare/cleanup things for the sagas or do common error handling. Another common use case might be to start and later stop a database transaction that will then be used during the sagas execution.

### Configuration

Modules to be used need to be configured during startup by using the ```callModule```method of the builder. There can be multiple modules at the same time. All of them are called in advance before the sagas are executed.

```java
MessageStream msgStream = EventStreamBuilder.configure()
        .usingSagaProviderFactory(sagaProvider)
        .callingModule(new LogModule())
        .build();
```

The above snippet starts a new saga-lib message stream and configures a custom *LogModule* that will be used during message handling.

### Module Implementation

The next example shows a simple module that just logs every message being handled as well as errors.

```java
public class LogModule implements SagaModule {
    private static final Logger LOG = LoggerFactory.getLogger(LogModule.class);

    @Override
    public void onStart(final ExecutionContext context) {
        LOG.debug("handle incoming message {}", context.message());
    }

    @Override
    public void onFinished(final ExecutionContext context) {
        LOG.trace("message handling finished {}", context.message());
    }

    @Override
    public void onError(final ExecutionContext context, final Object message, final Throwable error) {
        LOG.error("There was an error handling message {}", message, error);
    }
}
```

Usually modules should be used to perform logic independent of the incoming message itself. Therefore the message is not a direct parameter of the *onStart* and *onFinished* method. However, as shown in the above example it can be retrieved via the context if necessary.