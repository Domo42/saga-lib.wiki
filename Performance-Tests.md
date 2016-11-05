The mesurements have been performed using the JMH test suite in this repository:  
https://github.com/Domo42/saga-lib/tree/master/jmh-test

```
JMH 1.15
VM version: JDK 1.8.0_111, VM 25.111-b14  
VM invoker: C:\Program Files\Java\jre1.8.0_111\bin\java.exe  
VM options: -XX:+UseG1GC -Xmx2048m -Xms1024m  
Warmup: 10 iterations, 1 s each  
Measurement: 1 iterations, 10 s each  
Timeout: 10 min per iteration  
Threads: 1 thread, will synchronize iterations  

Benchmark                            Mode              Score          Units
measureAnnotationHandlerThroughput   thrpt       1069725.575          ops/s
measureAnnotationSagaThroughput      thrpt        328334.044          ops/s
measureAutoTypedHandlerThroughput    thrpt        459040.800          ops/s
measureDescriptionHandlerThroughput  thrpt        920189.797          ops/s
measureDescriptionSagaThroughput     thrpt        277420.140          ops/s
measureAnnotationHandlerAverage       avgt             0.932          us/op
measureAnnotationSagaAverage          avgt             3.043          us/op
measureAutoTypedHandlerAverage        avgt             2.203          us/op
measureDescriptionHandlerAverage      avgt             1.058          us/op
measureDescriptionSagaAverage         avgt             3.602          us/op
```

The values are from my home computer which is an Intel Core i7 6700K 4GHz. Results may very depending on the hardware used.

# How to read the data.

## Single Handlers

There are tests for handler using only a single message inheriting from either the _SingleEventSaga_ (measureAnnotationHandler), the _AbstractHandler_(measureDescriptionHandler) and _AbstractAutoTypedHandler_(measureAutoTypedHandler). The annotation and description based handler take both about 1µs to execute. However, the auto typed handler is notably slower by a little more than 1µs. Depending on your application this might or might not be negligible.

## Stateful Sagas

The stateful saga tests are executed on average within 3 and 3.5µs. The tests a different in a way that they include two messages to be handled. One is starting the saga and requires state to be saved. The other message will finish it and trigger a cleanup. This means with the default hash-table based state storage, one has to account for roughly 1.5µs per message being handled.