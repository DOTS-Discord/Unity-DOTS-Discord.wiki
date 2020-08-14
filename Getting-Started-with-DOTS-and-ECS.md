So, just days after 2020.1 was release, I personally had a difficult time getting my head around the ECS stack. Being an experienced developer, and experienced with Unity, I honestly felt dumb.

If you're just getting into ECS, you might feel the same way. Don't, it's not you. It's the documentation.

So, here are my recommendations of the things that helped me sort out what's what. Even though they're a bit dated, the meat of the concepts are there, and maybe they can help you see some light in tunnel.

### I recommend reviewing in this order

1. [Understanding data-oriented design for entity component systems - Unity at GDC 2019](https://www.youtube.com/watch?v=0_Byw9UMn9g)
2. [Converting your game to DOTS - Unite Copenhagen 2019](https://youtu.be/BNMrevfB6Q0)
3. [Entity Component System for Unity: Getting Started](https://www.raywenderlich.com/7630142-entity-component-system-for-unity-getting-started)
4. [Options for Entity Interaction](https://www.youtube.com/watch?v=KuGRkC6wzMY)
5. [GameObject Conversion and SubScene](https://gametorrahod.com/game-object-conversion-and-subscene/)

Here's a big list of [additional external resources](https://github.com/DOTS-Discord/Unity-DOTS-Discord/wiki/External-Information-Sources) (tutorials, videos, etc) for further study.


## DOTS Installation instructions
Here are instructions on how to [install the DOTS packages](https://github.com/DOTS-Discord/Unity-DOTS-Discord/wiki/Installing-DOTS-Package-in-Unity-2020.1), and also a list of the [latest DOTS packages](https://github.com/DOTS-Discord/Unity-DOTS-Discord/wiki/Current-Packages).


## What Next?
Well, the best way is to get into it by doing. I recommend making a new project and then trying some simple things out yourself. Make some ECS things. Make some Jobs.

Then, isolate one small system in your current Unity project that could possibly benefit. Benchmark it before importing the DOTS packages, in Release mode. If you didn't benchmark, you're just guessing, and that's not very scientific of you is it now?

Convert that one system to DOTS the best you can. Benchmark it again. Is it faster? Does it use less CPU? Is it slower? Why?

If it's faster, you win. Evaluate your next move.

If it's slower, you didn't lose. But try to determine why. You might be surprised, and you will definitely learn something new


Best of luck on your journey!