_by Script_

> ECS 0.13

**Important:** Make sure that the GameObject to which you attach the DotsTerrainCollider has the same transform values as the original terrain.

***


### DotsTerrainCollider.cs

```C#
[DisallowMultipleComponent]
public class DotsTerrainCollider : MonoBehaviour, IConvertGameObjectToEntity, IDeclareReferencedPrefabs
{
    public TerrainData terrainData;
        
    public PhysicsCategoryTags belongsTo;
    public PhysicsCategoryTags collidesWith;
    public int groupIndex;
    public TerrainCollider.CollisionMethod collisionMethod; 
        
    public void Convert(Entity entity, EntityManager dstManager, GameObjectConversionSystem conversionSystem)
    {
        conversionSystem.DeclareAssetDependency( this.gameObject, terrainData );
        dstManager.AddComponentObject( entity, this );
    }
        
    public void DeclareReferencedPrefabs( List<GameObject> referencedPrefabs )
    {
        referencedPrefabs.AddRange( terrainData.treePrototypes.Select( i => i.prefab ) );
    }
}

```

### DotsTerrainConversionSystem.cs

```C#

[UpdateAfter( typeof( PhysicsBodyConversionSystem ) )]
public class DotsTerrainColliderConversionSystem  : GameObjectConversionSystem
{
    protected override void OnUpdate( )
    {
        Entities.ForEach( ( DotsTerrainCollider physicsTerrain ) =>
        {
            var collisionFilter = new CollisionFilter
            {
                BelongsTo = physicsTerrain.belongsTo.Value,
                CollidesWith = physicsTerrain.collidesWith.Value,
                GroupIndex = physicsTerrain.groupIndex
            };

            var ent = GetPrimaryEntity( physicsTerrain );

            var treeColliders = CreateTreeColliderInstances( physicsTerrain.terrainData, this );
            var terrainCollider = CreateTerrainCollider( physicsTerrain.terrainData, physicsTerrain.collisionMethod, collisionFilter );
            treeColliders.Length++;

            var terrainAndTrees = treeColliders.AsArray( );
            terrainAndTrees[treeColliders.Length - 1] = terrainCollider;

            DstEntityManager.AddComponentData( ent, new PhysicsCollider( )
            {
                Value = CompoundCollider.Create( terrainAndTrees )
            } );

            DstEntityManager.RemoveComponent<DotsTerrainCollider>( ent );

            treeColliders.Dispose( );
        } );
    }


    private static NativeList<CompoundCollider.ColliderBlobInstance> CreateTreeColliderInstances(
        TerrainData terrainData, GameObjectConversionSystem conversionSystem )
    {
        var prototypes = terrainData.treePrototypes;

        var prefabs = new List<Entity>( );

        foreach ( var prototype in prototypes )
        {
            var prefab = conversionSystem.GetPrimaryEntity( prototype.prefab );

            if ( prefab == Entity.Null ) Debug.LogException( new Exception( "Failed to resolve Tree Prototype" ) );

            prefabs.Add( prefab );

        }

        var instances = new NativeList<CompoundCollider.ColliderBlobInstance>( terrainData.treeInstances.Length, Allocator.TempJob );

        foreach ( var tree in terrainData.treeInstances )
        {
            var treePosition = ( float3 ) tree.position * terrainData.size;

            if ( !conversionSystem.DstEntityManager.HasComponent<PhysicsCollider>( prefabs[tree.prototypeIndex] ) )
                continue;

            var collider = conversionSystem.DstEntityManager.GetComponentData<PhysicsCollider>( prefabs[tree.prototypeIndex] );

            if ( !collider.IsValid ) continue;

            instances.Add( new CompoundCollider.ColliderBlobInstance( )
            {
                Collider = collider.Value,
                CompoundFromChild = new RigidTransform( Quaternion.Euler( 0, tree.rotation, 0 ), treePosition )
            } );
        }

        return instances;
    }

    private static CompoundCollider.ColliderBlobInstance CreateTerrainCollider( TerrainData terrainData,
        TerrainCollider.CollisionMethod collisionMethod, CollisionFilter filter )
    {
        var size = new int2( terrainData.heightmapResolution, terrainData.heightmapResolution );
        var scale = terrainData.heightmapScale;

        var colliderHeights = new NativeArray<float>( terrainData.heightmapResolution * terrainData.heightmapResolution, Allocator.TempJob );

        var terrainHeights = terrainData.GetHeights( 0, 0, terrainData.heightmapResolution, terrainData.heightmapResolution );


        for ( int y = 0; y < size.y; y++ )
        for ( int x = 0; x < size.x; x++ )
        {
            var height = terrainHeights[x, y];
            colliderHeights[y + x * size.x] = height;
        }


        var colliderBlobInstance = new CompoundCollider.ColliderBlobInstance
        {
            Collider = TerrainCollider.Create( colliderHeights, size, scale, collisionMethod, filter ),
            CompoundFromChild = new RigidTransform {pos = 0, rot = quaternion.identity}
        };

        colliderHeights.Dispose( );

        return colliderBlobInstance;
    }
}
```


***