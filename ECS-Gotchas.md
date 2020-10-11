Here are a list of common or difficult to debug issues when working with ECS

### IConvertGameObjectToEntity MonoBehaviour In Namespace
For hybrid entities, they won't convert properly if the MonoBehaviour is in a namespace. They will work in the editor just fine, but they won't be loaded in correctly when you're loading a scene.

### ClientServerBootstrap.CreateServerWorld(World defaultWorld, string name) From UI Event
CreateServerWorld will freeze the **editor** if called from a function called by a ui event. i.e. Button.onClick -> HostGame() -> `ClientServerBootstrap.CreateServerWorld(World.DefaultGameObjectInjectionWorld, string "HostServerWorld")`

This can be avoided by running it from a coroutine that starts with `yield return new WaitForEndOfFrame();`

So: Button.onClick -> delegate { StartCoroutine("HostWorld");} -> IEnumerator HostGame() -> `ClientServerBootstrap.CreateServerWorld(World.DefaultGameObjectInjectionWorld, string "HostServerWorld")`