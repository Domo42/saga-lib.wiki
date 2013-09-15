### Starting the saga lib

The lib is started using the provided builder class. It will use default implementations for things like persistence and timeouts
if not specified otherwise. The *build()* method returns an instance ready to be used.

```java
MessageStream msgStream = EventStreamBuilder.configure()
        .usingSagaProviderFactory(sagaProvider)
        .build();
```

This will start the saga lib with the following default behaviors:
* **In-Memory-Storage** The state of saga not finished will be stored in a dictionary in memory. The access is thread synchronized. To use a different kind of storage mechanism implement the interface ```StateStorage``` and provide an instance on the builders ```usingStorage``` method.
* **Java Timers** When requesting timeouts in memory Java Timers will be used to trigger Timeout messages. To change this behavior implement the interface ```TimeoutManager``` and provide an instance on the builders ```usingTimeoutManager``` method.
* **Classpath Scanning** During startup the saga-lib needs a list of all types implementing the ```Saga``` interface. By default the current classpath is scanned using the [reflections] library. This can be changed by creating a custom implementation of ```TypeScanner``` and setting the instance on the builders ```usingScanner``` method.

### Saga Provider

Something the the user of the saga-lib always has to set is a possibility for the lib to create new instances of the actual saga type. This is done by providing an instance of the ```SagaProviderFactory``` interface as shown in the example above. This interface is responsible to return a specific ```Provider<T>``` when requested capable to create new saga instances. The ```Provider<T>``` interface is defined in by [JSR-330]. [Guice] as well as [Spring] both support JSR-330 so it is quite easy to create a custom providers. Using JSR-330 has the benefit that the lib does not depend on a specific dependency injection (DI) framework and still allows developers to use DI techniques like constructor injection for saga implementations.

The saga lib provides a separate **saga-lib-guice** maven artifact that already implements ```SagaProviderFactory``` and forwarding all instance creation requests to Guice.

If no dependency injection library is used the consumer of the library is responsible to create a saga instance itself. The following code snippet shows a simple example of a *SagaProviderFactory* implementation supporting only one type of saga (```MySaga```). 

```java
private static class MySagaProviderFactory implements SagaProviderFactory {
        @Override
        public Provider<? extends Saga> createProvider(final Class sagaClass) {
            return new Provider<MySaga>() {
                @Override
                public MySaga get() {
                    return new MySaga();
                }
            };
        }
    }
```

[reflections]: https://github.com/ronmamo/reflections
[JSR-330]: http://jcp.org/en/jsr/detail?id=330
[Guice]: https://code.google.com/p/google-guice/
[Spring]: http://www.springsource.org/spring-framework