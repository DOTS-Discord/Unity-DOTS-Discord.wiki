```c#
using Unity.Entities;

...

SimulationSystemGroup simulationGroup = World.DefaultGameObjectInjectionWorld.GetExistingSystem<SimulationSystemGroup>();
FixedRateUtils.EnableFixedRateWithCatchUp(simulationGroup, UnityEngine.Time.fixedDeltaTime);
```