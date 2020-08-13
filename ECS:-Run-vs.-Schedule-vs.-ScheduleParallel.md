`ECS: 0.13`

Firstly, what do these things do?

Lets take a simple ForEach query:

```C#
Entities
   .ForEach(ref Translation, in MyComponent) {
        //Your Work
   })
   .???()
```


Run()
Will execute the job right now. This is useful when you know it's going to needed immediately

Schedule()
Will execute the job to run, when it can. This is useful when you know it's needed sometime, but it's not urgent.

ScheduleParallel()
Will execute the job to run when it can, but the iteration of the loop will be broken down into threads as it can.


## Cool, so We use ScheduleParallel for Everything?

Not really.

It's important to understand that scheduling and tracking a multi-threaded job incurs overhead. While Unity is working hard to reduce this overhead, there is still a penalty.

There's also sometimes a penalty to running something right now. This pauses however Unity had optimized the call to your system and forces a potentially expensive operation to run.

There's also a logistics penalty for Schedule. When do you get your data? Is it timed correctly? If you've setup your system dependencies then it should be OK, but if you haven't paid attention before, it might be worthwhile understanding how that works.

## So What's the Takeaway?

I want to fill this in with a workflow chart, but for now here's some general takeaways.

### When to Use ScheduleParallel

When you will confidently have hundreds/thousands of something that are homogenous. It allows the System to stream that data into the CPU efficiently across multiple cores. In this case, the scheduling overhead is minimal.

There's also the possibility that this works well if you have just a few Entities in the query, but have a very heavy compute in the ForEach. You'll need to benchmark this though on your target platform, understanding what heavy compute really means.

### When to Use Run

When it needs to be _right now_. A case for this is initialization, where you need to be assured that the task was run. This is rarer than you think though, if you've set up your dependency and data topology correctly. Let Unity do it's magic.

### When to use Schedule

This should be your default if you're working on small quantities of Entities on each query. You keep in mind the dependencies and have them clearly marked on your systems. Your data topology in IComponentData structs is optimal. You've setup your code in the system to be Burst capable. You are zen.

## Final Thoughts
The only way to really know is to run against actual game data and situations, and profile. Not hypothetical data just to prove you can put big numbers on the screen, but actual realistic data that represents gameplay in a variety of situations.

An easy way to do this is just collect the counts of things in a system, and spit that out every second. Your things per second, or TPS, and then play the game and log that. Now, run your simulations against those numbers in your spawners, over about that same frequency of change.


## An Unproven Experiment
In theory, if during profiling you notice a significant discrepancy between Schedule and ScheduleParallel as the game spools up, you could change your scheduling based on quantity.

Lets say in this example, that below around 600 it runs better on average as Schedule, and above up to the maximum of 2000 it runs better on ScheduleParallel

```C#
int count = 0;
Entities.WithAll<Translation, MyComponent, MyOtherComponent>().ForEach((in Translation w, in MyComponentt, in MyOtherComponentf) => { qty++; } ).Run();

if (count > 600) {
   Entities
      .ForEach(ref Translation, ref MyComponent, in MyOtherComponent) {
           //Your Work
      })
      .ScheduleParallel();
}
else {
   Entities
      .ForEach(ref Translation, ref MyComponent, in MyOtherComponent) {
           //Your Work
      })
      .Schedule();
}
```