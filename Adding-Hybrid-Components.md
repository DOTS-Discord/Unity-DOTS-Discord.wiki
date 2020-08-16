Hybrid Components are ways to interface the traditional GameObject approach with the Entity Component System. This is useful if you want to use existing functionality but have it entities driven (e.g. Animator). It's important to note that the companion system will strictly dictate the transforms from entities specifically.

For example, if you wanted to drive transforms with Unity's Physx components (e.g. `Rigidbody`), the transforms will ***not update*** as the transformations have to be set on the Entities side (e.g, `LocalToWorld`/`Translation` component data).

## Adding a Hybrid component

```cs
using UnityEngine;

public class AuthoringComponent : MonoBehaviour, IConvertGameObjectToEntity
{
  public Animator Animator;

  public void Convert(Entity entity, EntityManager dstManager, GameObjectConversionSystem conversionSystem) {
    conversionSystem.AddHybridComponent(Animator);
  }
}
```

## Accessing the Component
```cs
using Unity.Entities;
using UnityEngine;

public class AnimatorParamsSystem : SystemBase
{
  protected override void OnUpdate() 
  {
    Entities.ForEach((Animator animator) => // You cannot access hybrid components with a ref keyword (the pattern won't match)
    {
      // Do some logic with the animator. For example you can set the animator parameters.
    }).WithoutBurst().Run(); // Hybrid components are not compatible with Burst compiler as they are managed objects.
  }
}
```

