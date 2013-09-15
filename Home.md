# saga-lib

The saga-lib is a Java library to organize domain events. The goal is to organize state and activities triggered by any sort of messages.

This lib makes it easy for a developer to focus on the actual state changes and message handling. To do this the persistence of state as well as the possible escalation using timeouts is separated from the business code.

* [[Initialize|Initialize]]
* [[Writing Sagas|Sagas]]
* [[Timeouts|Timeouts]]
* [[Execution Order|Execution]]
* [[Guice Integration|Guice]]

Performance to expect from the saga-lib together with guice:
* [[Performance-Tests|Performance-Tests]]