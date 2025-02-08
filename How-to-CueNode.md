**Well, there's no CueNode like Unreal GAS.**

I don't think everybody would directly use those built-in components. (e.g. AudioSource, Animation, ParticleSystem, etc.) In most projects, people will do with appropriate wrapper classes/managers.

In concept, CueNode is just a kind of ProcessNode. Just put it after your effects.

## Example 1

```csharp
using System.Collections.Generic;
using Physalia.Flexi;

public class PlayVfxNode : ProcessNode
{
    public Inport<IReadOnlyList<Unit>> units;
    public Inport<string> vfxName;
    public Inport<string> sfxName;
    public Inport<BoneType> boneType;
    public Inport<bool> followBone;

    protected override FlowState OnExecute()
    {
        IReadOnlyList<Unit> units = this.units.GetValue();
        VfxManager vfxManager = Container.VfxManager;  // Get user defined vfx manager

        if (!string.IsNullOrEmpty(vfxName))
        {
            for (var i = 0; i < units.Count; i++)
            {
                // Use your custom way to do "cues"
                vfxManager.PlayVfx(vfxName, targets[i], boneType, followBone);
            }
        }

        if (!string.IsNullOrEmpty(sfxName))
        {
            for (var i = 0; i < units.Count; i++)
            {
                vfxManager.PlaySfx(sfxName, targets[i]);
            }
        }
        
        return FlowState.Success;
    }
}
```

## Example 2

Sometimes you might even want to create new abstract node to share the same code. You can inherit from ProcessNode.

```csharp
[NodeColor("#F2B03D")]
public abstract class CueNode : ProcessNode
{
    public Inport<bool> ownerOnly;

    protected sealed override FlowState OnExecute()
    {
        if (CanPlayCue())
        {
            HandleCue();
        }
        return FlowState.Success;
    }

    protected virtual bool CanPlayCue()
    {
        // Some example cases
        // e.g. It's already played before while network resimulation, so return false.
        // e.g. This runs in no-graphic server, so always return false.

        return true;
    }

    protected abstract void HandleCue();
}
```
