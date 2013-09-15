### Starting the saga lib

The lib is started using the provided builder class. It will use default implementations for things like persistence and timeouts
if not specified otherwise. The *build()* method returns an instance ready to be used.

```java
MessageStream msgStream = EventStreamBuilder.configure()
        .usingSagaProviderFactory(sagaProvider)
        .build();
```