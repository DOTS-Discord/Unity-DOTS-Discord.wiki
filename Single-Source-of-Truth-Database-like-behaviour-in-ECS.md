## Basic example 1:

### MonoBehaviour Singleton Class with a NativeContainer

A Monobehaviour script featuring utilizing a singleton pattern that instantiates a NativeContainer can be used share access across all ECS systems and worlds.

For this example, we will use a NativeHashMap.

### GameState.cs

```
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
        Debug.Log("Hey! The MonoBehaviour is working... here's entry 1: " + test);
    }
    public void Update(){ }
    public void Destroy()
    {
        State.Dispose();
    }
}
```

The NativeHashMap called "State" can now be accessed globally by any System.

```
public class ExampleSystem : SystemBase
{
  float test;

      GameState.State.TryGetValue(1, out test);
      Debug.Log("Hey! The System is working... here's entry 1: " + test);

        Entities.ForEach((ref ExampleComponent exampleComponent) => { }).Run();
    
}
```