So, you're excited to learn DOTS/ECS. You watch some videos to get your feet wet, and your brain exploded in questions, such as 

"What is Data-Oriented Design and how do I imagine it?" OR..

"Why does the Entity Debugger separate stuff? How can I NOT separate them!?" OR...

"I'm an OOP guy and conceptualizing how stuff works in DOD is hard brrrrrr...!"

In this 2 part writing, I'll get you to visualizing DOTS and hopefully get you understand how Data-Oriented Design makes your game very, very fast.

But TL;DR, think databases.

### Terms
***


So first, let's define our terms. (in a 3-year-old way)

1. Entities - Is just an empty container, or for some, they're also indexes (I like to call them indexes too) that holds your Components(data).
2. Components - is your data; i.e. your ints, vector3's, floats, or what not. 
They **don't** have any function whatsoever, meaning that you can't do: `private void MyFunction(){/*some code here*/}`
3. Systems - They're the ones that have functions that acts on the Components to do some manipulation or what have you.
4. Archetype - basically a unique group of Components.


### Entities
***

First, let's visualize Entities. Let's assume that we want 3 Entities.

<!-- language: lang-none -->

    ==================================
    | Entity A |          |          |   
    ==================================
    | Entity B |          |          |   
    ==================================
    | Entity C |          |          |   
    ==================================

And that's it! Simple, right?

So Entities are nothing more than indexes; your Primary Keys in a database. But why do they exist though? What value do they serve?

Well, just like relational databases, if we make 2 tables, 1 table have a Primary Key, and the other doesn't have a Foreign Key to that table, we don't know who owns which data. You can have a Tree on the mountain and a rock in a lake, but since we don't have an Entity to serve as your Primary Key, your Tree can be under a lake and your Rock can be on a mountain. So they're very important to keep your data relative to one another.

Now this isn't representative of how Unity stores your data in memory. But it's just a helpful image for you to easily understand ECS.

### Components
***

Next, let's add some Components. Let's say we want to add a Position, Rotation, and Scale Component to the three Entities.

<!-- language: lang-none -->

    =============================================
    |          | Position | Rotation |   Scale  |
    =============================================
    | Entity A | x, y, z  | x, y, z  |  x, y, z |
    =============================================
    | Entity B | x, y, z  | x, y, z  |  x, y, z |
    =============================================
    | Entity C | x, y, z  | x, y, z  |  x, y, z |
    =============================================

They're basically your columns in our database analogy.

One of the things that makes ECS wickedly fast is linear memory layout. And this table above shows that.
Let's say you want to update all the positions of your Entities.
Well, all the CPU will do is change all the values that's in column 1, it doesn't need to turn left, right, or up to look for a Position Component, all it needs is to go down and change values, that it! This makes the instruction very predictable for the CPU to do.

#### Note: in memory, there isn't any particular order in them. But again, this is just visualization at a high-level.

### Systems and Querying data
***

Next, let's imagine Systems

In ECS we query the data we need and perform action on it, maintaining that predictability and reducing what your CPU needs to "look at". Let's see that in action.

<!-- language: cs -->
    Entities.ForEach((ref Position position, ref Scale scale) => 
    {
        /*some instruction here*/
    }).Run();`

(Don't mind what ref means or why I put it, it's a force of habit)

Now then in this simple lambda function, we need 2 Components, we need the Position Component and the Scale Component. This is how it looks like.

<!-- language: lang-none -->

    ==================================
    | Entity A | Position |   Scale  |
    ==================================
    | Entity B | Position |   Scale  |
    ==================================
    | Entity C | Position |   Scale  |
    ==================================

Similar to getting query results from your SQL statements, it will obviously return a table without the Rotation Component.

And like I said before, the system will move left to right, up to down, performing your task without skipping over a column or a row.

### Wait a minute?
***

`If this is how ECS is, why can't we just use lists or arrays then in monobehaviours and have a script that only has an update loop to work on them?`

Each Monobehaviour component is a class. Each class is a reference type. And each reference type is stored in the memory randomly. The purpose of ECS is making your CPU spend more time doing the work, rather than spend time waiting for the RAM to throw in another position variable because it somehow got stored at the other end of the memory address. ECS doesn't make sense now if your code is "spotty" in memory.

Cache-hits is also a big factor here,
What are cache hits? You see, the CPU is given an entire cache line. Line. Let that sink in. Imagine if you will that you need to process 1 single data. maybe it's a kilobyte of data. And your entire cache line is about 16KB (there's a math to compute for that, but I dont remember), and somehow that data is in the middle of the cache line. Once you process that data, the rest of the cache line gets dropped. That's a entire 15KB worth of fast memory that we just wasted.

Cache's are extremely fast and in Monobehaviour Unity, we're wasting all that cache lines just to process a single data. What we want, is to fill up that cache line top to bottom, left to right, and process them as a batch/group. Rather than one at a time.

That's why in ECS, data, and how you use and store that data, should be the central driving plot of your development.

### Archetypes
***

And finally, Archetypes. 

In short, an Archetype is a unique group of Components. Think of them as tables of your database.

Let's assume the example we have before. 

<!-- language: lang-none -->

    =============================================
    | Entity A | Position | Rotation |   Scale  |
    =============================================
    | Entity B | Position | Rotation |   Scale  |
    =============================================
    | Entity C | Position | Rotation |   Scale  |
    =============================================

So let's say that Position, Rotation, and Scale is an Archetype called PRS. Why? Because they all have the same Components. They are a unique group. Therefore, you can say that Entity A, B, and C belongs to the Archetype PRS, or they belong to this Table.

However, what if you add another Component? Let's say a Rendering Component to Entity B.

<!-- language: lang-none -->

    =========================================================
    | Entity A | Position | Rotation |   Scale  |           | 
    =========================================================
    | Entity B | Position | Rotation |   Scale  | Rendering |
    =========================================================
    | Entity C | Position | Rotation |   Scale  |           |
    =========================================================

Our Archetype PRS, becomes invalid because we have a Rendering Component in Entity B. So how do we make this valid? Simple. Make a new Archetype / Table and move the anomalous Entity.

<!-- language: lang-none -->

    Archetype PRS:
    =============================================
    | Entity A | Position | Rotation |   Scale  | 
    =============================================
    | Entity C | Position | Rotation |   Scale  |
    =============================================
    
    Archetype PRS-but-with-Rendering:
    =========================================================
    | Entity B | Position | Rotation |   Scale  | Rendering |
    =========================================================

And now our Archetypes are valid.

"What if we remove a component? Say that Scale Component of Entity A. What would happen?"

<!-- language: lang-none -->

    Archetype PRS:
    ==================================
    | Entity A | Position | Rotation | 
    =============================================
    | Entity C | Position | Rotation |   Scale  |
    =============================================
    
    Archetype PRS-but-with-Rendering:
    =========================================================
    | Entity B | Position | Rotation |   Scale  | Rendering |
    =========================================================
 
Well then, just like before, this violates Archetype PRS. So we need to create a new Archetype, and move the anomalous Entity.

<!-- language: lang-none -->

    Archetype PR-but-no-Scaling:
    ==================================
    | Entity A | Position | Rotation | 
    ==================================
    
    Archetype PRS:
    =============================================
    | Entity C | Position | Rotation |   Scale  |
    =============================================
    
    Archetype PRS-but-with-Rendering:
    =========================================================
    | Entity B | Position | Rotation |   Scale  | Rendering |
    =========================================================


"But how is this useful? Aren't we just making it hard for the CPU to process data?"

Oh no, we're not. Just like querying with INNER JOIN or multiple tables in a FROM statement, it will only return as 1 table for your CPU to process on.

And, imagine this, you have lots of processing cores in your CPU. Unity's ECS has the flexibility to process 1 thread per each archetype! Making your instructions finish faster even if you have lots of Entities separated in lots of Archetypes.

And that's it for part 1 of visualizing dots. Hope you guys are now able to clearly visualize how ECS works and make better coding decisions. In the next post, I'll discuss on how to visualize chunks, shared components, tags, blob assets, and worlds. See you there!

Part 2 (writing)