```c#
using Unity.Entities;

...

void OnStartRunning() {
    var simulationGroup = World.DefaultGameObjectInjectionWorld.GetExistingSystem<SimulationSystemGroup>();
    FixedRateUtils.EnableFixedRateWithCatchUp(simulationGroup, UnityEngine.Time.fixedDeltaTime);
}
```