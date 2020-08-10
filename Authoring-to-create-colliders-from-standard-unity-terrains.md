> ECS 0.13

**Important:** The authoring scripts DotsTerrainCollider and DotsTreeCollider cannot be on the same GameObject.

***


### DotsTerrainCollider.cs

```C#
    [DisallowMultipleComponent]
    public class DotsTerrainCollider : MonoBehaviour, IConvertGameObjectToEntity
    {
        public TerrainData terrainData;
        
        [SerializeField] public PhysicsCategoryTags belongsTo;
        [SerializeField] public PhysicsCategoryTags collidesWith;
        [SerializeField] public int groupIndex;
     
        public void Convert(Entity entity, EntityManager dstManager, GameObjectConversionSystem conversionSystem)
        {
            conversionSystem.DeclareAssetDependency( this.gameObject, terrainData );
            dstManager.AddComponentObject( entity, this );
        }
    }
```

### DotsTreeCollider.cs

```C#
    [DisallowMultipleComponent]
    public class DotsTreeColliders : MonoBehaviour, IConvertGameObjectToEntity, IDeclareReferencedPrefabs
    {
        public DotsTerrainCollider terrainCollider;

        private void OnValidate( )
        {
            if ( terrainCollider.transform == this.transform )
                throw new Exception( "Tree Collider cannot be on same Transform as the Terrain Collider" );
        }

        public void Convert( Entity entity, EntityManager dstManager, GameObjectConversionSystem conversionSystem )
        {
            conversionSystem.DeclareAssetDependency( this.gameObject, terrainCollider.terrainData );
            
            dstManager.AddComponentObject( entity, this );
        }

        public void DeclareReferencedPrefabs( List<GameObject> referencedPrefabs )
        {
            var terrainData = terrainCollider.terrainData;

            referencedPrefabs.AddRange( terrainData.treePrototypes.Select( i => i.prefab ) );
        }
    }
```

### DotsTerrainConversionSystem.cs

```C#

    [UpdateAfter(typeof( PhysicsBodyConversionSystem ))]
    public class DotsTerrainColliderConversionSystem : GameObjectConversionSystem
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
             
                DstEntityManager.AddComponentData(ent, CreateTerrainCollider(physicsTerrain.terrainData, collisionFilter));
                DstEntityManager.RemoveComponent<DotsTerrainCollider>( ent );
            } );

            Entities.ForEach( ( DotsTreeColliders treeColliders ) =>
            {
                var terrainCollider = treeColliders.terrainCollider;

                var ent = GetPrimaryEntity( treeColliders );
                
                CreateTreeColliders( ent, DstEntityManager, terrainCollider.terrainData, terrainCollider.transform, this );
                DstEntityManager.RemoveComponent<DotsTreeColliders>( ent );
            } );
        }
        
        
        private static void CreateTreeColliders( Entity entityToAddTheColliderTo, EntityManager entityManager, TerrainData terrainData, Transform terrainTransform, GameObjectConversionSystem conversionSystem )
        {
            var prototypes = terrainData.treePrototypes;

            var prefabs = new List<Entity>( );
            
            foreach ( var prototype in prototypes )
            {
                var prefab = conversionSystem.GetPrimaryEntity( prototype.prefab );

                if ( prefab == Entity.Null )
                    Debug.LogException( new Exception( "Failed to resolve Tree Prototype" ) );
                
                prefabs.Add( prefab );

            }

            var instances = new NativeList<CompoundCollider.ColliderBlobInstance>( terrainData.treeInstances.Length, Allocator.TempJob );
            
            foreach ( var tree in terrainData.treeInstances )
            {
                var treePosition =  (float3) tree.position * terrainData.size;

                if ( !conversionSystem.DstEntityManager.HasComponent<PhysicsCollider>( prefabs[tree.prototypeIndex] ) )
                    continue;
                
                var collider = conversionSystem.DstEntityManager.GetComponentData<PhysicsCollider>( prefabs[tree.prototypeIndex] );

                if ( !collider.IsValid )
                    continue;
                
                instances.Add( new CompoundCollider.ColliderBlobInstance( )
                {
                    Collider = collider.Value,
                    CompoundFromChild = new RigidTransform( Quaternion.Euler( 0, tree.rotation, 0 ), treePosition )
                } );
            }
            
            entityManager.AddComponentData( entityToAddTheColliderTo, new Translation
            {
                Value = terrainTransform.position
            } );

            entityManager.AddComponentData( entityToAddTheColliderTo, new Rotation
            {
                Value = terrainTransform.rotation
            } );

            entityManager.AddComponentData( entityToAddTheColliderTo, new PhysicsCollider
            {
                Value = CompoundCollider.Create( instances )
            } );

            instances.Dispose( );
        }
        
        private static PhysicsCollider CreateTerrainCollider(TerrainData terrainData, CollisionFilter filter)
        {
            var physicsCollider = new PhysicsCollider();
            var size = new int2(terrainData.heightmapResolution, terrainData.heightmapResolution);
            var scale = terrainData.heightmapScale;
 
            var colliderHeights = new NativeArray<float>(terrainData.heightmapResolution * terrainData.heightmapResolution, Allocator.TempJob);
 
            var terrainHeights = terrainData.GetHeights(0, 0, terrainData.heightmapResolution,
                terrainData.heightmapResolution);
 
         
            for (int y = 0; y < size.y; y++)
            for (int x = 0; x < size.x; x++)
            {
                var height = terrainHeights[x, y];
                colliderHeights[y + x * size.x] = height;
            }
 
            physicsCollider.Value = TerrainCollider.Create(colliderHeights, size, scale,
                TerrainCollider.CollisionMethod.VertexSamples, filter);
            
            colliderHeights.Dispose();
 
            return physicsCollider;
        }
    }

```


***