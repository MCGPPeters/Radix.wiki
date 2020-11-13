When getting events from an event store, the events are made available as EventDescriptors to the runtime:
```
public class EventDescriptor<TFormat>
    {

        public EventDescriptor(TFormat @event, ExistingVersion existingVersion, EventType eventType)
        {
            Event = @event;
            ExistingVersion = existingVersion;
            EventType = eventType;
        }

        public TFormat Event { get; }
        public EventType EventType { get; }

        public ExistingVersion ExistingVersion { get; }
    }
```
It contains the event, serialized in the TFormat (for instance Json). Formats are required to be strongly typed. It also contains the EventType, which represents the type of the event in a string representation.

