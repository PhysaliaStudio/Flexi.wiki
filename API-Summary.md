### Customize Actors

Define your ability owner by deriving from `Actor`, ex. units, cards, etc.

**Example**

```csharp
public class Unit : Actor
{
    private readonly UnitData unitData;

    public Unit(UnitData unitData, AbilitySystem abilitySystem) : base(abilitySystem)
    {
        this.unitData = unitData;
    }
}

// Specify stats and starting values you need
unit.AddStat(StatId.HEALTH, 100);
unit.AddStat(StatId.ATTACK, 10);

// Create ability instances
Ability ability = unit.AppendAbility(abilityAsset);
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
            targets[i].ModifyStat(StatId.HEALTH, -value);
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

- `bool AbilitySystem.TryEnqueueAndRunAbility(ability/ies, eventContext)`
- `bool AbilitySystem.TryEnqueueAbility(ability/ies, eventContext)` + `void AbilitySystem.Run()`

**Example**

```csharp
bool success = abilitySystem.TryEnqueueAndRunAbility(unit.Abilitiees, eventContext);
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
        abilitySystem.TryEnqueueAbility(heroUnit.Abilities, context);
        for (var i = 0; i < enemyUnits.Count; i++)
        {
            abilitySystem.TryEnqueueAbility(enemyUnits[i].Abilities, context);
        }
    }
    ```
