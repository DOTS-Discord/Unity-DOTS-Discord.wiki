_by Gearless#1951_

> Unity 2020.1.0f1
> Entities 0.13.0-preview.24
> Unity Physics 0.4.1-preview July 27, 202

Just find me on the discord if you have any questions
***


### Draft.cs

checks all pairs of entities in query with raw pointer access 

```C#

public struct Draft : IComponentData {public float3x2 Value;}

public unsafe class CalculateDraftSystem : SystemBase
{
    EntityQuery draftQuery;
    public static int count=0;
    private int batch_size = 60;

    
    // basically, this system checks the positions of all related entities against each other and,
    // if any of them are aligned, adds some amount to their draft vector in that direction
    protected override void OnUpdate()
    {
        // count is incremented by external systems whenever an entity with draft is created
        var draftData = new NativeArray<Draft>(count, Allocator.TempJob);
        var gotLTW = Dependency;
        var ltw = draftQuery.ToComponentDataArrayAsync<LocalToWorld>(Allocator.TempJob, out gotLTW);
        Dependency = new CalculateDraftJob
        {
            batch_size = batch_size,
            DraftLTW = ltw,
            DraftData = (Draft*) draftData.GetUnsafePtr()
        }.Schedule(1 + (count / batch_size), 32, gotLTW);
        // we cant write the changes back until the above is complete, so add it as a dependency to the write operation
        draftQuery.AddDependency(Dependency);
        var writeOutput = Dependency;
        
        // This is the final output.  We copy the data back to the components from our array.
        draftQuery.CopyFromComponentDataArrayAsync(draftData, out writeOutput);
        
        // we cant deallocate this array until after writeOutput is finished, so I put it in a job on its own
        this.Dependency = (new DeallocateJob {CompArray=draftData}).Schedule(writeOutput);
        
    }
    
    // empty job to asynchronously deallocate array
    public struct DeallocateJob : IJob
    {
        [ReadOnly] [DeallocateOnJobCompletion] public NativeArray<Draft> CompArray;
        public void Execute() { }
    }
     
    protected override void OnCreate()
    {
        draftQuery = GetEntityQuery(
            typeof(Draft),
            ComponentType.ReadOnly<LocalToWorld>()
        );
    }
    
    [BurstCompile]
    struct CalculateDraftJob : IJobParallelFor
    {
     [ReadOnly] [DeallocateOnJobCompletion] public NativeArray<LocalToWorld> DraftLTW;
     [NativeDisableUnsafePtrRestriction] public Draft* DraftData;
     [ReadOnly] public int batch_size;
     
     public void Execute(int jobIndex)
     {
         for (int i = jobIndex * batch_size; i < math.min((jobIndex * batch_size) + batch_size, DraftLTW.Length); i++)
         {
             for (int j=0;j<DraftLTW.Length; ++j)
             {
                 var BFromA = DraftLTW[j].Position - DraftLTW[i].Position;
                 var draftInfluence = math.normalize(BFromA) * math.abs(1 / math.lengthsq(BFromA));
                 DraftData[i].Value +=  new float3x2(
                     math.max(0, draftInfluence),
                     math.min(0, draftInfluence)
                 );
             };
         };
     }
    }
}

```

***
