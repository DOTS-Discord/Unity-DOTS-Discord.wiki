```c#
using Unity.Entities;

...

var simulationGroup = World.DefaultGameObjectInjectionWorld.GetExistingSystem<SimulationSystemGroup>();
FixedRateUtils.EnableFixedRateWithCatchUp(simulationGroup, UnityEngine.Time.fixedDeltaTime);
```