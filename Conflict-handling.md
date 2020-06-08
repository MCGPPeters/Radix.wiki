A command is atomic. If there is a true concurrency conflict (according to business rules), no event that could be generated as a result of the command will be added to the stream and the issuer of the command should be informed so this the issuer can respond to the changed. Otherwise, even if there is a concurrency conflict in the technical sense, the command will be applied to the new state. The command could still fail, but not because there was a technical concurrency error.

The best approach for checking for and handling true concurrency conflicts (as opposed to technical optimistic concurrency exceptions) is to:

- Get all events since the expected version ( > the expected version, which is maintained by the runtime as part of the (meta) state of the aggregate actor) from the event stream. For each of resulting event (could be none) check if there is a conflict according to business defined rules (conflict resolution). 
    - If the are no conflicts, apply the event to the currents state and set the expected version to the version of the applied event. Go to the next step. 
    - Otherwise there is a true concurrency conflict. Discard the command (and signal the issuer of the command => todo). END
- Evaluate the command and get the resulting transient events if the command could be handled given the current state. Try to append these events to the event stream in the event store 
  - if it fails because of transient errors, retry according to the transient error handling policy
  - In the case of an optimistic concurrency error, go back to the first step
  - If successful, we are END

Radix assumes the event store properly supports optimistic concurrency

There is a function delegate, that represents the (potentially very complex) logic of conflict determination, that has to be provided as an setting of the bounded context (CheckForConflict).