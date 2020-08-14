# Frequently Asked Questions

1. [Millions of things going on at once! Where do I sign up?!](#millions-of-things-going-on-at-once-where-do-i-sign-up)
2. [I'm new to Unity, should I use DOTS or ECS?](#im-new-to-unity-should-i-use-dots-or-ecs)
3. [I'm new to programming, should I use DOTS?](#im-new-to-programming-should-i-use-dots)

## Millions of things going on at once! Where do I sign up?!
Not so fast. You really have to understand the state of things with ECS and DOTS in general.

Right now, Unity is releasing it as a developer preview. As of Unity 2020.1 it's [even more difficult to install](https://github.com/DOTS-Discord/Unity-DOTS-Discord/wiki/Installing-DOTS-Package-in-Unity-2020.1). Documentation is non-existent and/or terrible. A YouTube video or a forum post from even a few months ago might be telling you to use APIs that are deprecated today.

Is there hope? Yes.

But, we really recommend you only come into DOTS if:
1. You have a pressing technical blocker and you feel the DOTS stack could solve it
2. OR - You're willing to wade through the poor or non-existent documentation and out of date examples
3. OR - You have lots of time on your hands and are willing to get your hands dirty learning the future of Unity
4. OR - You're crazy enough to release a game with highly experimental preview technology. You mad lad / lass, you.

## I'm new to Unity, should I use DOTS or ECS?
For DOTS, and making Jobs... I would say yes, as long as you understand that the API does change now and again and you'll want to keep it up to date.

Jobs, Unity.Mathematics and the Burst Compiler can add so much performance to your game, even used here in there in spots that are computation heavy. Getting into this workflow you'll learn about the Unity Profiler, structuring and creating Jobs, and managing that data that will serve you well for years to come.

For ECS, really... I recommend no. Nobody will stop you, but recommend this mostly because the documentation is terrible, and secondly the current system is in a state of wild fluctuation and you'll need to be updating lots of code a few times a year.

You can make great games without ECS and the existing MonoBehaviour workflow. We've all done it for years, and there's hundreds of thousands of things made with Unity using this workflow. The documentation, tutorials, and reference materials are excellent. You have so much resources in this workflow at your disposal, and it will make your life so much easier.

Game development is difficult enough as it is. Keep an eye on ECS, check out how we recommend you structure GameObjects (link needed), but learn to build things first and come back when it's more mature.

## I'm new to programming, should I use DOTS?

No. Please. Just.... don't.

There's lots of excellent resources (link) for learning to program C# in Unity. Quite a few free and paid versions get you from knowing absolutely nothing about coding, to making an actual game that does things on your phone, your web browser, PC, or Raspberry Pi. That's pretty cool! Do that.

If you're interested in functional programming, or Entity Component Systems in general, there's also many existing engines that have robust and mature ECS systems. Some even in C# if that's your desire. (link) Check these out first, and come revisit DOTS when it ticks over to 1.0.