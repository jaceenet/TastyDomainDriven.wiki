Define a new command

```csharp
    public sealed class SomeCommand : ICommand
    {
        //random properties to illustrate an command

        public QuestionId QuestionId { get; set; }

        public AnswerId AnswerId { get; set; }

        public ParticipantId Author { get; set; }

        public string Answer { get; set; }

        public DateTime Timestamp { get; set; }
    }
```

Define your first AggregateService:

```csharp
public class ChatService : AggregateService<MyAggregate>,
        IAcceptCommand<SomeCommand>
    {
        public ChatService(IEventStore eventStorage)
            : base(eventStorage)
        {
        }

        public void When(SomeCommand cmd)
        {
            this.Update(cmd.QuestionId, x => x.SomeCommand(/*command arguments*/, cmd.Timestamp));    
        }
    }
```

The call `this.Update(...)` will request the aggregates EventStream from `IEventStore` and execute the method defined on the Aggregate. 

If you need to create a new aggregate X because aggregate Y exist. You could use this syntax:

`this.Create<AggregateXID, AggregateY, AggregateYID>(cmd.AggregateYID, y => y.CreateX(cmd), cmd.AggregateXID);`

This will load Aggregate Y first, then a function on aggregate Y will return a new instance of aggregate X, maybe with some parameters from aggregate X's state.

```csharp
        // Method on AccountY
        public AggregateX CreateX(CreateAggregateXCommand cmd)
        {
            if (State.IsCreated)
            {
                var ax = new AggregateX();
                ax.Create(new AggregateXID(cmd.AggregateXID), cmd, State.Id);
                return ax;
            }

            throw new Exception(string.Format("No aggregateY found!")); ;
        }
```

You need an event. They are immutable but has a public setter for the serialize feature to work, but best practice would be to have private setters defined.

```csharp
[Serializable]
    public sealed class SomeEvent : IEvent
    {
        //constructors left out

        public string SomeProperty { get; set; }

        public IIdentity AggregateId { get; set; }

        public Guid EventId { get; set; }

        public DateTime Timestamp { get; set; }
    }
```

Our aggregate is our transaction safe boundary. You can only update one aggregate with an command. If you need to manage things between aggregates, you will need to make an saga (another topic).

```csharp
    public class MyAggregate : AggregateRoot<AggregateState>
    {
        public void SomeCommandAction(arguments...)
        {
            //Do any checks against state here. Some of the arguments could come from the state too.

            //Update the aggregate state with a new Event
            this.Apply(new ReplyEvent(id, State.SomePropertyFromCurrentState, timestamp));
        }
    }
```

At last when the event is applied, we need to accommodate the state change to our aggregate. If you have added an event you can't revert back. You will need to apply a new event that change the state back again.

```csharp
public class AggregateState : AggregateState, IStateEvent<SomeEvent>
    {
        public AggregateState()
        {
            this.SomeText = string.Empty;
        }

        // private setters are important, only event can change states here.
        public string SomeText { get; private set; }

        public void When(SomeEvent e)
        {
            //this is triggered when our event is persisted
            this.Id = e.AggregateId;
            this.SomeText = e.SomeProperty;
        }
    }
```