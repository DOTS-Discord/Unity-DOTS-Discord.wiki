## Let's break down the Data Oriented Technology Stack

DOTS is the umbrella name for Unity's suite of engine features, which aim to bring high performance to Unity.
The core of DOTS is comprised of 3 parts:

1. The Entity Component System
2. The Job System
3. The Burst Compiler

Together they lay out the foundation upon which Unity will base other modules(such as navigation, audio and physics), though they may be used independently of each other.

#### "But what the h*ll are they?"

## The Entity Component System(ECS)

Is an architectural pattern that is mostly comprised of Entities, Components and Systems. Entities are just containers for your Components which are the data of your Entities, and Systems process that data. With Unity's ECS, it aims to address some of the performance cost with the current gameObject implementation.

1. Not data cache friendly.
2. Not instruction cache friendly.
3. Entanglement of data, and code. (it does not mean that you can't declare variables in systems)

### Unity's ECS is not a subsystem! It's basically its own engine in and of itself.

I've recently met people who has this misconception that ECS can be mixed in with whatever existing current workflow you have. Or you can use Hybrid ECS and also use Monobehaviours right next to each other.

While the latter isn't purely wrong, it's just not the recommended approach.

You must come into the mindset that if you're going ECS, you are going into another engine itself. Just like how you chose Unity over Unreal, you are making a choice between 2 "versions" of Unity, Classic(or Traditional or MonoBehaviour) Unity and ECS Unity.

#### "In that case, what is Hybrid ECS?"

Right now, with Entities package 0.13 as of writing, we have a lot of stuff missing to take advantage of Pure ECS, like for example an animation component. So where do we get one? From Classic Unity!

What the Hybrid approach does, is we "borrow" stuff that we currently do not have. One part of your game is doing stuff that classic Unity has, while another part takes advantage of fast-cache-hitting code.

#### "Then why not just go with that? I can write my MonoBehaviours AND ECS at the same time!"

Yeah... no. 

MonoBehaviours requires GameObjects, when you add the Convert to Entity MonoBehaviour Component on it, that GameObject gets destroyed and put into the ECS engine. More over, Unity will most likely throw away that Monobehaviour. And even if it doesn't, and say you have some function in there or data in there, you wont get the benefit of using fast code because you have a "part" of your data somewhere in memory. At SOME point, you will need to go "out" of ECS code to OOP code. 

While there is the option of "Convert and Inject", it just means that there's 2 of the same "stuff" that you want, increasing complexity AND compute time for your game!

#### "So what do I do then? Most of my stuff that I bought from the asset store needs GameObjects existing? I also don't want to have double the stuff"

Short answer is: Nothing. It is really one or the other! You either need to write up your own tools for ECS Unity or stick with the tried and true Classic Unity.

That's why in [this page](https://github.com/DOTS-Discord/Unity-DOTS-Discord/wiki/FAQ#im-new-to-unity-should-i-use-dots-or-ecs) we really recommend that you do not dive into ECS yet if you do not want to break your existing MonoBehaviour workflow.

#### "So what's the compromise then? What's a good way to write fast high performance code without going to the hassle of ECS Unity?"

Enter, the Job System and the Burst Compiler.

## Job System

The job system is a system where you can write multi-threaded code natively onto the thread.

It's basically async in C# but without C#'s safety net. Primitive, barbaric, prone to mem leaks if you're not careful, but fast and beautiful.

Now the job system doesn't necessarily mean it doesn't HAVE safety checks. In fact, Unity has very strict safety checks to keep your game from memory leaking. Such as it doesn't like managed objects, objects in general, only blittable types. But its crazy fast.

#### "But what am I going to do with it if it doesn't take GameObjects in?"

You can compute for math related problems. OR you can do a sorting algo while your game is running. OR you can make your own multi-threaded physics system. The ideas are endless!

Humor me with this example, let's say that you have 500 cubes. And you want to make them jump randomly using some force. And your force is whatever a decimal place of pi, a random generator that RNG's between (1Billion - 10Billion) picks. Meaning it's either the 1-billionth decimal place or the 9.99-billionth decimal place of Pi. And instead of working on an existing data you want to compute for it. 

We all know that computing for pi is crazy difficult. And considering that you need to do that 500 times, you can now imagine the level bottleneck that you'll get from it.

Now then, your computer has, what, a minimum of 8 CPU threads? Why not use those? Instead of looping 500 times, you can now loop for 63 times! You've significantly reduced the number of times you need to compute by spreading the workload to other threads!

But your next problem is computing for pi. The cost of computing it is still the same. Then just use the Burst Compiler.

## Burst Compiler

Without going through the tiny-bit details of the Burst Compiler and SIMD instructions. Here's the TL;DR: **Free performance boost.**

Yes, you heard that right, you can gain performance boost on your jobs for the low-low-price of free!

#### "Nah, you must be messing with me"

All you need is to add a `[BurstCompile]` on your Job struct and watch that Job fly.

#### "Really, how?"

Yes, really. And as for the how part, I don't want to delve into it. It's too much for this page.

### "Okay, but you haven't answered my original question: a good compromise for fast-pace code without changing my MonoBehaviour work flow"

The thing with the Job System and its complimentary, the Burst compiler, they can be used outside of ECS. Sure, they're part of DOTS, but the main driving plot of DOTS is to use ECS. Otherwise, it's possible for them to be used outside of ECS. Sure, you don't get the benefit of linear memory layout, but you still get the benefit of multi-threading and free performance boost!

Now isn't that a good compromise?