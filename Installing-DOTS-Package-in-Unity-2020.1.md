In Unity 2020.1, [Unity decided to hide many developer and preview packages](https://forum.unity.com/threads/visibility-changes-for-preview-packages-in-2020-1.910880/). They're now a bit more difficult to install.

## The Gist:
1. Go into Project Settings and Enable Preview Packages
2. Open the Package Manager
3. Click the + icon and and select "Add Package from git URL..."
4. Paste in the following: com.unity.rendering.hybrid
5. Click "Add"
6. Take your hand off the mouse. No, I'm not kidding, wait a few seconds. It's likely coming....
7. You may need to click an empty space in the Package Manager if nothing happens in 10 seconds
8. You should see progress bars and then the Hybrid Rendering package appear in the In Project list

For a list of all current DOTS packages, see [here](https://github.com/DOTS-Discord/Unity-DOTS-Discord/wiki/Current-Packages).

### Note:

The Entities package won't appear in your Package Manager.

But you can check the Hybrid Renderer's dependencies and you'll see it's checked. If you want to see the Entities package in your Package Manager, paste in "com.unity.entities" in the "Add Package from git URL..." and click "Add"

That trick also works with all the packages on the [list](https://github.com/DOTS-Discord/Unity-DOTS-Discord/wiki/Current-Packages)


## Hidden Packages
Here's a full list of packages that will no longer be visible in Package Manager:

* com.ptc.vuforia.engine
* com.unity.2d.entities
* com.unity.ai.planner
* com.unity.aovrecorder
* com.unity.assetbundlebrowser
* com.unity.assetgraph
* com.unity.barracuda
* com.unity.barracuda.burst
* com.unity.build-report-inspector
* com.unity.cloud.userreporting
* com.unity.collections
* com.unity.connect.share
* com.unity.dots.editor
* com.unity.entities
* com.unity.film-tv.toolbox
* com.unity.google.resonance.audio
* com.unity.immediate-window
* com.unity.mathematics
* com.unity.meshsync
* com.unity.multiplayer-hlapi
* com.unity.package-manager-doctools
* com.unity.package-manager-ui
* com.unity.package-validation-suite
* com.unity.physics
* com.unity.platforms
* com.unity.platforms.android
* com.unity.platforms.linux
* com.unity.platforms.macos
* com.unity.platforms.web
* com.unity.platforms.windows
* com.unity.playablegraph-visualizer
* com.unity.render-pipelines.lightweight
* com.unity.rendering.hybrid
* com.unity.renderstreaming
* com.unity.scene-template
* com.unity.simulation.client
* com.unity.simulation.core
* com.unity.simulation.capture
* com.unity.simulation.games
* com.unity.standardevents
* com.unity.streaming-image-sequence
* com.unity.test-framework.performance
* com.unity.tiny.all
* com.unity.transport
* com.unity.upm.develop
* com.unity.vectorgraphics
* com.unity.webrtc
* com.unity.xr.googlevr.android
* com.unity.xr.googlevr.ios
* com.unity.xr.legacyinputhelpers
* com.unity.xr.oculus.android
* com.unity.xr.oculus.standalone
* com.unity.xr.openvr.standalone
* com.unity.xr.arsubsystems
* com.unity.xr.interactionsubsystems
* com.unity.xr.windowsmr.metro