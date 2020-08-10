_by AlexWilkinson_

> ECS 0.13

A common question in ECS is "How do I store data that can be shared between Systems?". These examples answer that question.

Please be aware that ECS needs "blittable" types for jobs / parallel processing. You will want to make sure you are copying what you need out of the NativeContainer into variables (of blittable types) instead of referencing the NativeContainers data directly.

Additionally, during an ECS parallel job you will need to modify the NativeContainer using buffers, as to avoid overwriting data that is currently being read by other Systems.

## Basic example 1:

### MonoBehaviour Singleton Class with a NativeContainer

A MonoBehaviour script featuring utilizing a singleton pattern that instantiates a NativeContainer can be used share access across all ECS systems and worlds.

For this example, we will use a NativeHashMap.

### GameState.cs

```C#
public class GameState : MonoBehaviour
{
    private static GameState instance;

    public static GameState Instance { get { return instance; } }

    public static NativeHashMap<int, float> State;

    private void Awake()
    {
        if (instance != null && instance != this)
        {
            Destroy(this.gameObject);
        }
        else
        {
            instance = this;
        }

        State = new NativeHashMap<int, float>(3, Allocator.Persistent);
        State.TryAdd(1, 542.234f);
        State.TryAdd(2, 132.234f);
        State.TryAdd(3, 31.234f);

        float test;

        State.TryGetValue(1, out test);
        Debug.Log("Hey! The NativeContainer is working... here's entry 1: " + test);
    }

    public void Update(){ }

    public void Destroy()
    {
        State.Dispose();
    }

}
```

The NativeHashMap called "State" can now be accessed globally by any System. 

The nice thing about this approach is there is virtually no "boiler plate" that has to be added to each System to access the shared data.

```C#
public class ExampleSystem : SystemBase
{
  float test;

      GameState.State.TryGetValue(1, out test);
      Debug.Log("Hey! The System is working... here's entry 1: " + test);

        Entities.ForEach((ref ExampleComponent exampleComponent) => { }).Run();
    
}
```

## Basic example 2:

### GetOrCreateSystem on a System with a NativeContainer

This method is similar to basic example 1, but keeps everything in ECS "land" by using a System. 

The System is then "injected" into other Systems with the EntityManager.World.GetOrCreateSystem<SystemName>(); method.

```C#
public class GameState : SystemBase
{
   
    public NativeHashMap<int, int> StateMaster = new NativeHashMap<int, int>(2, Allocator.Persistent);

    protected override void OnCreate()
    {

        StateMaster.TryAdd(1, 5);
        StateMaster.TryAdd(2, 6);

        int test;

        StateMaster.TryGetValue(1, out test);
        Debug.Log("Hey! The GameState NativeContainer is working... here's entry 1: " + test);

    }

    protected override void OnDestroy()
    {
        StateMaster.Dispose();
    }

}
```

The NativeHashMap called "StateMaster" can now be accessed globally by any System that "injects" it. 



```C#
public class ExampleSystem : SystemBase
{

    NativeHashMap<int, int> State; 

    int test;

    protected override void OnCreate()
    {
        State = EntityManager.World.GetOrCreateSystem<GameState>().StateMaster;
    }

    protected override void OnUpdate()
    {

      State.TryGetValue(1, out test);

      Debug.Log("Hey! The System is working... here's entry 1: " + test);

      Entities.ForEach((ref ExampleComponent exampleComponent) => {  }).Run();

    }

}
```