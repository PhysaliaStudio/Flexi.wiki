### Customize Actors

Define your ability owner by deriving from `Actor`, ex. units, cards, etc.

**Example**

```csharp
public class Unit : Actor
{
    private readonly UnitData unitData;
    
    private int _health;
    
    public int Health { get => _health; set => _health = value; }

    public Unit(UnitData unitData, AbilitySystem abilitySystem) : base(abilitySystem)
    {
        this.unitData = unitData;
    }
}

// Specify stats and starting values you need
unit.Health = 100;
unit.AddStat(StatId.ATTACK, 10);

// Setup ability data
// Normally you only need to append for index 0, below is just example.
AbilityData abilityData = abilityAsset.Data;
for (var groupIndex = 0; groupIndex < abilityData.graphGroups.Count; groupIndex++)
{
    // Save the source data to tell the system that this actor has this ability.
    AbilityDataSource abilityDataSource = abilityData.CreateDataSource(groupIndex);
    var container = new AbilityDataContainer { DataSource = abilityDataSource };
    unit.AppendAbilityDataContainer(container);

    // Explicitly cache the abilities in pools if necessary.
    // Normally you should because instantiating abilities is really expansive.
    if (!abilitySystem.HasAbilityPool(abilityDataSource))
    {
        abilitySystem.CreateAbilityPool(abilityDataSource, 2);
    }
}
```

### Customize Contexts

**Contexts** are for telling your system **"what happened in detail?"**.  
They should be custom data classes and it's you to decide how to handle these contexts.

There are 3 kinds of contexts as **marker interfaces**:

- `IEventContext`: For (1) starting running the ability queue, or (2) notifing game event happened.
- `IChoiceContext`: For notify a choice happened and pause.
- `IResumeContext`: For resume from the paused state, and normally respond to the choice.

**Example**

```csharp
public class DamageEvent : IEventContext
{
    attacker = attacker,
    targets = new List<Unit>(targets),
    amount = value,
}
```

### Customize Nodes

**Example**

```csharp
[NodeCategory("Card Game Sample")]
public class DamageNode : ProcessNode
{
    public Inport<Unit> attackerPort;
    public Inport<IReadOnlyList<Unit>> targetsPort;
    public Inport<int> valuePort;

    protected override AbilityState DoLogic()
    {
        var attacker = attackerPort.GetValue();
        var targets = targetsPort.GetValue();
        if (targets.Count == 0)
        {
            return AbilityState.RUNNING;
        }

        var value = valuePort.GetValue();
        for (var i = 0; i < targets.Count; i++)
        {
            targets[i].Health -= value;
        }

        EnqueueEvent(new DamageEvent
        {
            attacker = attacker,
            targets = new List<Unit>(targets),
            amount = value,
        });

        return AbilityState.RUNNING;
    }
}
```

### Run Abilities

Run your abilities with the following API:

- `bool AbilitySystem.TryEnqueueAbility(Actor, IEventContext)`
- `bool AbilitySystem.TryEnqueueAbility(AbilityDataContainer, IEventContext)`
- `bool AbilitySystem.TryEnqueueAbility(List<AbilityDataContainer>, IEventContext)`
- `void AbilitySystem.Run()`

**Example**

```csharp
_ = abilitySystem.TryEnqueueAbility(unit, eventContext);
abilitySystem.Run();
```

### Handle Context Events

There are some events you should register or implement.

-   `event Action<IEventContext> EventOccurred`  
    Triggered from your custom nodes, this event is for presenting what happened.
    
-   `event Action<IChoiceContext> ChoiceOccurred`  
    Triggered from your custom nodes, this event is for presenting a choice.
    
-   `Action<IEventContext> EventResolveMethod`  
    This is not an event but a pure delegate. Cached event contexts will be resolved at specific timing. You should decide how to chain more abilities by custom iteration.
    
    **Example**
    
    ```
    // Iterate each unit to chain more abilities
    private void ResolveEvent(IEventContext context)
    {
        abilitySystem.TryEnqueueAbility(heroUnit, context);
        for (var i = 0; i < enemyUnits.Count; i++)
        {
            _ = abilitySystem.TryEnqueueAbility(enemyUnits[i], context);
        }
    }
    ```
