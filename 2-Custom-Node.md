## Our Goal

- Connect Flexi and our system with `AbilityContainer`.
- Create a data object and interact with it.
- Create some custom nodes to use.

## Connect our system to Flexi

0. Continue from the Hello World quickstart.
1. Rename our previous `Test` class to `GameSystem`.
   - Remember need to rename both the file and the class.
   - If you use `GameManager` as name, it will Unity default icon. I don't like it so I don't use that name.

2. Extend our `AbilityContainer`. Inject `GameSystem` into `DefaultAbilityContainer`, so we can get our `GameSystem` from our custom nodes later.

```csharp
public class DefaultAbilityContainer : AbilityContainer
{
    private GameSystem _gameSystem;

    public GameSystem GameSystem => _gameSystem;

    public DefaultAbilityContainer(GameSystem gameSystem, AbilityData abilityData, int groupIndex)
        : base(abilityData, groupIndex)
    {
        _gameSystem = gameSystem;
    }
}
```

4. Remember to modify constructor usage.

```csharp
public class GameManager
{
    private void Awake()
    {
        // ...
        // Other contents
        // ...

        // Modify this line since the constructor changed.
        _container = new DefaultAbilityContainer(this, _asset.Data, 0);
    }

    // ...
    // Other contents
    // ...
}
```

## Create custom node

1. Create a new class named `Data`, and write some code in `GameSystem` to modify `Data`.

```csharp
public class Data
{
    public int value;
}

public class GameManager
{
    private readonly Data _data = new();

    // ...
    // Other contents
    // ...

    public void AddDataValue(int value)
    {
        _data.value += value;
        Debug.Log($"Data value: {_data.value}");  // Print log so we can trace.
    }
}
```

2. Create our new node, to call `GameManager.Add()`.
   - Create a node class derived from `DefaultProcessNode`, which is a extend from our `FlexiExtend.cs`.
   - Override `OnExecute()`, and call `GameManager.Add()`.

```csharp
using Physalia.Flexi;

[NodeCategory("Test/Process")]
public class AddDataValueNode : DefaultProcessNode
{
    protected override FlowState OnExecute()
    {
        Container.GameSystem.AddDataValue(5);
        return FlowState.Success;  // Always return FlowState.Success for normal cases.
    }
}
```

3. Create a new ability asset.
   - Name it as `AddValue` and draw as below.  
   - You can find our `AddDataValueNode` in `Test/Process`, as written in `NodeCategory`.
   - Remember to save.

   ![custom-node-example-1](https://github.com/user-attachments/assets/6a8d80a9-74d5-47e5-b603-01d7cf08716f)

4. Go to scene. Change the asset from `HelloWorld` to this `AddValue` at the field.
5. Let's go! Play and press Space to see.

## Extra - Modify change amount

We don't want that magic number in the `AddDataValueNode`. It should be modifiable in graph.

1. Add a inport field.

```csharp
public class AddDataValueNode : DefaultProcessNode
{
    public Inport<int> value;  // Add an inport that shows in graph

    protected override FlowState OnExecute()
    {
        Container.GameSystem.AddDataValue(value);  // Use the value from inport
        return FlowState.Success;  // Always return FlowState.Success for normal cases.
    }
}
```

2. Modify the inport value in `AddValue` asset.
3. Play and try!

## Extra - Use value from ValueNode

1. Create a node named `RandomIntNode`. This time we make it derived from `DefaultValueNode`.
   - We need 2 inport for minmax, and 1 outport for result.
   - Override `EvaluateSelf()`, to set the ourport value.

```csharp
using Physalia.Flexi;
using UnityEngine;

[NodeCategory("Test/Value")]
public class RandomIntNode : DefaultValueNode
{
    public Inport<int> min;
    public Inport<int> max;
    public Outport<int> result;

    protected override void EvaluateSelf()
    {
        result.SetValue(Random.Range(min, max));
    }
}
```

2. Open the `AddValue` asset. Try yourself to work with the new `RandomIntNode`.
3. Play and try!


