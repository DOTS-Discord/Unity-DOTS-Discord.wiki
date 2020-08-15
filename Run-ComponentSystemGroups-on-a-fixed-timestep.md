```c#
using Unity.Entities;

...

protected override void OnStartRunning() {
    var simulationGroup = World.DefaultGameObjectInjectionWorld.GetExistingSystem<SimulationSystemGroup>();
    FixedRateUtils.EnableFixedRateWithCatchUp(simulationGroup, UnityEngine.Time.fixedDeltaTime);
}
```