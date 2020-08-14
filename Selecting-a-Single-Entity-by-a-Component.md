_by AlexWilkinson_

> ECS 0.13

One of the most confusing things when you first start using ECS is "If everything is processed in batches, how do I just select ONE entity? I just want to select my player"!

Fear no more - this is the simplest way to select a single Entity. 

Selecting a single Entity allows us to add Components, or get a value from a Component on that Entity for use in another System. For example, you may need your Player's world location in another System that directs monsters towards their location!

For this example, we will select our Player Entity by "tagging" it with a Player Component. 

Attach this Component script to your player's GameObject in Unity's Editor window. You could also add this Component through code if you're instantiating your player's Entity that way.

### Player.cs

```C# 

[GenerateAuthoringComponent]

public struct Player : IComponentData { }

```

This first example is how to run a System on your Player Entity itself. Technically if multiple Entity's had our Player Component on them, they would all be affected by this System. However, we only "tagged" our one Entity, so this System will only affect it.

### SystemPlayerMove.cs

```C#
public class SystemPlayerMove : SystemBase
{
    protected override void OnUpdate()
    {

        Entities
        .ForEach((ref Translation translation, in Player player) =>
        {
          // In this example Entity ForEach loop we are accessing our Player's Translation component, 
          // so we can move them around! In fact, we can access virtually any Component 
          // (by adding a ref to it in our ForEach loop) on our Player entity and modify it here.

          translation.value.x += 1;


        }).Run();
    }
}
```

#### Using `WithAll` instead of `in`

The `in` statement is used for reading only data that's inside the component. But what are we reading from a tag? While the above example is correct, a better solution is to use the `WithAll<>()`. Think of WithAll<>() as a filter.

```C#
public class SystemPlayerMove : SystemBase
{
    protected override void OnUpdate()
    {

        Entities
        .WithAll<Player>()
        .ForEach((ref Translation translation) =>
        {

          //As you can see, using with all, you get the same entity as if using you're
          //using the in statement.

        }).Run();
    }
}
```
#### `WithAll` `WithAny` `WithNone`

Now this is already beyond the purpose of this page. But allow me briefly touch on these so you can better select a single entity from your potentially thousands of entities.

1. WithAll - all components must be present in the entity to be filtered in.
2. WithAny - any one of these components must be present in the entity to be filtered in.
3. WithNone - none of these components should be present to be filtered in.

Note that it said components, with an s; plural. You can use any component and how many components to serve as your filter!

`WithAny<Player, Smallfry, Boss>()`

### Using `GetSingletonEntity()`

In this next System, we are going to pull data from our Player Entity into a DIFFERENT System - one that isn't iterating directly over the Player Entity's data in it's forEach loop, and would normally not have access to it.

We are using the GetSingletonEntity() method, which means there can only be ONE Entity with the Player Component on it for this to work! The method will return an error otherwise.

### SystemMonstersChasePlayer.cs

```C#

public class SystemMonstersChasePlayer : SystemBase
{    
    public EntityQuery playerQuery;
    public Entity playerEntity;

    protected override void OnCreate()
    {
        // These lines make sure an Entity with the Player component exists
        // before we try to grab the Entity!
        playerQuery = GetEntityQuery(ComponentType.ReadOnly<Player>());
        RequireForUpdate(playerQuery);
    }

    protected override void OnStartRunning()
    {
        // Get the only Entity that has the Player Component on it! 
        // There must only be one Entity with the Player Component on it, or this will not work!

        playerEntity = GetSingletonEntity<Player>();
    }

    protected override void OnUpdate()
    {     
       // Now that we have a reference to the Player Entity, we can grab data from 
       // any Component on it that we want!
        Translation playerEntityTranslation = GetComponent<Translation>(playerEntity);

        Entities.ForEach((ref Monster monster) => {
            
         // You could have all the monsters chase the player around by
         // using playerEntityTranslation.Value here!

       }).WithoutBurst().Run();

    }
}
```
