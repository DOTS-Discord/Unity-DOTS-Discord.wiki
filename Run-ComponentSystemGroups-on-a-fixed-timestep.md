This is available as of Entities 0.14, but this is NOT the final API design for this, to the best of my knowledge. It is likely to change, and the further from that release you are, the more likely you should double check this!

```c#
using Unity.Entities;

...

protected override void OnStartRunning() {
    var simulationGroup = World.DefaultGameObjectInjectionWorld.GetExistingSystem<SimulationSystemGroup>();
    FixedRateUtils.EnableFixedRateWithCatchUp(simulationGroup, UnityEngine.Time.fixedDeltaTime);
}
```