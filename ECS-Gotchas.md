Here are a list of common or difficult to debug issues when working with ECS

### IConvertGameObjectToEntity MonoBehaviour In Namespace
For hybrid entities, they won't convert properly if the MonoBehaviour is in a namespace. They will work in the editor just fine, but they won't be loaded in correctly when you're loading a scene.