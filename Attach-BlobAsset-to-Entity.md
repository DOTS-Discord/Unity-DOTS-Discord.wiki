_Example code from Timboc thrown up here by Alex_

```C#
public struct MyBlobAsset {
  public BlobArray<Unity.Entities.Hash128> hashes;
}

public struct BlobICD : IComponentData {
  public BlobAssetReference<MyBlobAsset> Blob;
}

BlobAssetReference<MyBlobAsset> blobAssetReference = default;
using (BlobBuilder blobBuilder = new BlobBuilder(Allocator.Temp))
{
  ref BTaggedBlobAsset blobAsset = ref blobBuilder.ConstructRoot<MyBlobAsset>();
  BlobBuilderArray<Hash128> hashArray = blobBuilder.Allocate(ref blobAsset.hashes, 1);
  hashArray[0] = new Hash128();
  blobAssetReference = blobBuilder.CreateBlobAssetReference<MyBlobAsset>(Allocator.Persistent);
}
dstManager.AddComponentData(entity, new BlobICD() { Blob = blobAssetReference });

Entities.ForEach((in BlobICD blobData) => {
  ref var entityHashes = ref blobData.Blob.Value.hashes;
}
```