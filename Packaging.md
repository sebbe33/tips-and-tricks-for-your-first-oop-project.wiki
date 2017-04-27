# Packaging
Packages in Java is a way of encapsulating classes, interfaces, etc. into logically divided divisions (e.g. components). Through the use of packages you achieve structure in your code, as well as increase modularity and navigability. While this sounds great, it can be tricky to package correctly. As always, there is not a "right way" to do it. At a high level, there are two strategies for packaging: _Package-By-Layer_ and _Package-By-Feature_.

## Package By Layer 
When following this strategy, you package first and foremost by the layers of your application. Usually, at a top level your layers are _model_, _view_, _controller_, _utils_, and perhaps a few more. In such a case, your packages would look something like this:
* com.silly.game._model_
* com.silly.game._controller_
* com.silly.game._view_
* com.silly.game._utils_

Then, of course, each top-layer package may contain subpackages. Continuing with our silly game example presented in [[the article about Domain Models|Domain-Model]], an example of sub-packages for the _model_ top-layer package might be:
* com.silly.game.model
    * com.silly.game.model._character_ (containing Player, Enemy etc.)
    * com.silly.game.model._item_ (containing Weapon, Armor etc.)
    * com.silly.game.model._world_ (containing World and other related classes, Armor etc.)

The **benefits** of using package-by-layer are: 
1. it is uncomplicated and quite easy to understand. 
2. it allows for re-usability on a high level. For example, if you want to re-use only the model but not the view, a package-by-layer strategy won't give you much trouble. 
3. it works well for smaller-sized applications.

The **drawbacks** are:
1. it is hard to reuse individual features, since the implementation of one feature is spread out amongst multiple packages. For example, if you want to reuse the only character-related classes in the silly game example, their model is in the _model_ layer, whereas their views and controllers are in other layers. This quickly leads to
2. high coupling and low cohesion, i.e. we have strong dependencies between layers, and the implementation is spread out amongst layers.

## Package By Feature
Package-by-feature fixes some of the drawbacks of package-by-layer. Instead of packaging classes into layers, following this strategy you would package your code by features. An example of package-by-feature with the silly game example would be:

* com.silly.game._character_
* com.silly.game._item_
* com.silly.game._world_

This day, we would put all code related to e.g. Character in the character package, that includes model, views, controllers for character-related classes. Similarly, we would put all model, views, controllers for item-related classes in the item package. Thus we _package by feature_, instead of _layer_. Of course, if the amount of files in a package grows large, we can introduce subpackages that package layers. An example of that would be: 

* com.silly.game.character
    * com.silly.game.character._model_
    * com.silly.game.character._view_
    * com.silly.game.character._controller_
* com.silly.game.item
    * com.silly.game.item._model_
    * com.silly.game.item._view_
    * com.silly.game.item._controller_
* com.silly.game.world
    * com.silly.game.world._model_
    * com.silly.game.world._view_
    * com.silly.game.world._controller_

Using package-by-feature (if done right) may result in higher cohesion and lower coupling than using package-by-layer, especially as your application grows large. Since all feature-related code is contained within one package, the entire feature implementation, i.e. not only the model, may more easily be reused or removed. The drawback is that it may be hard to find suitable feature and manage dependencies between them, and if not done properly the whole thing might end up looking like a spider web. That said, **I would argue that the benefits of package-by-feature outweighs the drawbacks**.

## Defining Suitable Packages
No matter if you're using package-by-layer or package-by-feature you will at some point be faced with the problem of defining suitable packages, i.e. **what to include where?** How do you determine how many packages, which packages, and what level of abstraction to define them at? All good questions, and as always there is not right answer to this. There are some general guidelines which I think should be followed though.

The best way I have found to go about packaging is to think as a package as a _component_ of your application. Your application consists of several components and these components have dependencies on each other. The tricky thing is to manage these dependencies. Below follows a practical example of packaging the silly game example.

### Packaging the Silly Game Example
For the purpose of having a little more to work with, we extend our silly game example to include power-ups and power-downs, i.e. items which have a positive respectively negative effect on a player during a certain time period. This could for example be increased/decreased damage done by a weapon, increased/decreased health, but we do not include any specifics. The new, updated, domain model looks like this:

![](https://github.com/sebbe33/building-your-first-oop-project/raw/master/examples/domain_model/silly_game_with_powerups.png)

Now, how do we go about packaging this? To define components (packages), I like to think about a **logical dependency hierarchy**. What do I mean by this? Well, there are certain classes which inevitably will be logically dependent on others. For example, power-ups and power-downs are logically dependent that they have a Player to act on, otherwise they won't be of any use - they will just 'be there'. The same goes for Weapon; if we don't have a character we'll have no one to use the weapons, thus we can say that Weapon is logically dependent on Character. **Notice that we don't have a logical dependency the other way around**. A Player can still be useful without a gun, i.e. we could still use a Player to go round and explore the World; Granted - it wouldn't be a very exciting game, but nonetheless possible. 

When we have an idea about the logical hierarchy of our classes, we need to decide granularity of our components. For example, if we were to put Weapon, Armor, PowerUp, and PowerDown in the same package we would have quite coarse granularity, i.e. they are tied to each other and cannot be reused separately easily. For example, we couldn't easily remove the power-ups/downs and play the game only with Weapons/Armor. Instead, it makes more sense have one component _effect_, containing PowerUp and PowerDown-related classes, and one component _gear_, containing Weapon and Armor- related classes. This way, modularity is increased. Let's say that we have a component _character_, containing Player and Enemy-related classes. Both the _effect_ and the _gear_ component are then logically dependent on the _character_ component, as per previous argument. Theoretically, we should now be able to remove either the _effect_ component and/or the _gear_ component and play the game with decreased functionality. However, this is only theoretical, and we'll get to that in a minute.

How do you know when you've hit the right kind of granularity. One method, perhaps a bit naive, is to check if you can come up with a _meaningful_ name for the collection of classes in the package. For example, if we were to put Weapon, Armor, PowerUp, and PowerDown in the same package - what would its name be? I'm having a hard time coming up with a meaningful name to cover all those classes. If we instead split them up, like explained above, the names _effect_ and _gear_ describe their content in a meaningful manner. **If you can find a meaningful collection name you tend to have good granularity**.

Based on the discussions above, we come up with the following package structure, as shown in the figure below. Please not that the red arrows only are there to display the logical dependencies.


![](https://github.com/sebbe33/tips-and-tricks-for-your-first-oop-project/raw/master/examples/packaging/packaging_silly_game.png)


We decide to call this approach the **top-down** approach, since we tried to design our packages in such a way that they are modular from top to bottom (remember our reasoning that you could still play the silly game without powerups or without weapons). This makes the components (packages) modular _within_ our application. However, there are also certain drawbacks to this approach. Primarily, it is hard to implement and it can cause low cohesion within the code (more on this later). Another drawback is that, in this case, the package structure is not very re-usable in other projects. In fact, the only component that is re-usable, all by itself, is World. Therefore, we introduce an alternative to the top-down approach of packaging, namely the **bottom-up** approach. Basically this is the exact same thing, but all logical dependencies are turned upside down, resulting in the following dependencies between the packages:

![](https://github.com/sebbe33/tips-and-tricks-for-your-first-oop-project/raw/master/examples/packaging/packaging_silly_game_bottom_up.png)

In our case, the bottom-up approach favours reusability, since both the Effect and Gear component are not dependent on anything, and as such they can be re-used in another project as is (compared to only World in the top-down approach). Furthermore, the bottom-up approach is also a more natural way of modelling dependencies, seen from a programmers perspective. For example, it is natural that a Player in the Character component has, i.e. contains, Weapons and Armor etc. (think that a Player has a list with e.g. Armor items). As such, Player is dependent on the Weapon and Armor, and therefore the Character component is dependent on the Gear component. As it happens, this is exactly the way we modelled it in the domain model, and therefore it is much easier to implement than the top-down approach. However, this also comes at a price of reduced modularity within the application, since now we can't simply remove e.g. the Gear package and play the game without Weapons and Armor. 

Read on to find how you would implement code in such a way that actual dependencies match what the way we have imagined our logical dependencies.

## Dealing with dependencies
In the previous section we talked about logical dependencies between packages (components). They are useful for figuring out how to define your packages. However, implementing the code to follow these dependencies can be very tricky. First we have to know what an actual dependency is.

> A dependency from class A to class B is the usage of any method, variable, nested class, or other entities found in class B by class A. That is, if class A uses class B, then class A is dependent on class B.

**Why are we so interested in having dependencies in some form of hierarchy?**
Actually, it is not about the hierarchy itself - that is just a useful tool for finding a natural order of things. We are interested in having dependencies that are **non-circular**. What does that mean?

> A circular dependency is a set of dependencies such that there exist a dependency between classes A -> B, B -> C, and C -> A, where A != B. I.e., following a path of dependencies, there is at least one one path that leads back to the origin. 

_(We are primarily interested in avoiding circular dependencies between packages, meaning that in the above definition, classes A and B are in separate packages.)_

And why are circular dependencies so bad? Simply put, it decreases modularity. If we have circular dependencies between two packages, there is no way of using those packages (components) without one another - they always have to be used together. 

### Fixing circular dependencies
Thankfully, fixing circular dependencies is quite easy and there is a refactoring pattern which is quite generally applicable. First though, you should ask yourself if you have in fact placed the classes involved in a circular dependency in their correct packages? If not, maybe the the circular dependency will break if you move them to their correct packages. However, and I cannot stress this enough!

> It should make sense to move a class to break a circular dependency it's involved in. Don't just move it to avoid circular dependencies, but move it because it fits better somewhere else.

With that said, I made a little example, using the silly game, of an implementation which has a circular dependency. You will find the example [here](https://github.com/sebbe33/tips-and-tricks-for-your-first-oop-project/tree/master/examples/packaging/silly-game-with-circular-dependency/src). _Please refer to the code to follow along in the description of the problem_.

The circular dependency in the example is between Player and PowerUp. A Player has a list of PowerUps, and therefore there exists a dependency in the direction of Character package -> Effect package. Now, a PowerUp also takes in a Player, who are to be the subject of the PowerUp, in the argument of its constructor. Therefore there also exists a dependency in the direction of Effect package -> Character package, hence we have a circular dependency between Player and PowerUp. This is visualized by [STAN4j](http://stan4j.com/), a tool for helping you analyze and find circular dependencies.

<< TODO : Add screenshot of STAN analysis >>

To fixed this you have to decide which of the two dependencies above should be removed. I decide to follow bottom-up approach and have Player be dependent on PowerUp, but not the other way around. When you have decided, 
1. the next step is to define a new Interface, containing exactly and only the methods used by PowerUp on a Player. In this case, PowerUp uses a getter and a setter for Player's health points. Thus we defined a new Interface `HealthAffectable` with a getter and a setter (the same method signature as that of the getter and setter in the Character base class). We put this interface in the Effect package. 

2. Next up, we replace the usage of Player in PowerUp by the newly defined interface HealthAffectable. From now on the PowerUp knows only that its subject is a HealthAffectable, and that's all it needs to know. It does not need to know whether it is a Player, an Enemy, or something else with a health that it's affecting.

3. We make Player implement the HealthAffectable interface. 

Now we're done, and the refactored version of the code can be found [here](https://github.com/sebbe33/tips-and-tricks-for-your-first-oop-project/tree/master/examples/packaging/silly-game-without-circular-dependenies/src). Since HealthAffectable resides in the Effect package, there is no dependency in the direction of Effect package -> Character package anymore, and thus we have broken the circular dependency. It should be fairly easy to apply these steps on any similar problem. 

<< TODO : Add screenshot of STAN analysis when refactored >>

### Implementing the bottom-up approach.
The dependencies in the bottom-up approach tend to naturally follow the domain model. This is a perfectly valid solution. It should be fairly easy, by looking at the domain model, how to implement packages this way - just take the domain model and develop your implementation in a similar manner. For example, a Character has a weapon in the domain model, then that's what you should put in your Character implementation.


### Implementing the top-down approach.
The top-down approach is much more trickier, since it basically contradicts the domain model on all containment relations. For example, instead of a Player having PowerUp that he is affected by (as in the domain model), the PowerUp should have a reference to a Player (but not necessarily contain a Player). Therefore, we need some place to store for example all PowerUps (which using the bottom-up approach would be stored in Player). There are several ways to go about this. One of the easiest way is to create a data manager for each type of class/classes. This manager is tasked with retrieving the classes of a certain type, matching certain conditions. This all sounds very abstract, so let me give you an example:

We have a EffectDataManger for storing all PowerUps/PowerDowns used in the game. All PowerUps/PowerDowns have a reference to a Player who they affect. Now, we might in many situations want to retrieve the PowerUps affecting a certain Player. In the bottom-up approach this would be simple since the PowerUps are stored in Player. Since they here are stored in the PowerUpDataManager, we need to expose a method which returns all PowerUps that have a reference to a certain Player, passed as a parameter. Such a solution might look something like this:

![](https://github.com/sebbe33/tips-and-tricks-for-your-first-oop-project/raw/master/examples/packaging/silly_game_top-down_solution.png)

In a similar manner, data managers for other packages, dependent on some other package, can be implemented. All packages which are dependent on another package will need some sort of solution for storing data, e.g. a data manager.

### Which approach to chose? 
Which approach should you choose then? Top-down or bottom-up? If this is your first project, and you don't have a lot of experience with programming in general, the bottom-up approach is usually much simpler and I would then recommend it. If, however, you're up for a challenge, go for the top-down! It is not a choice between life and death; the important thing is

> Make a choice in which direction your dependencies between packages should exist and stick to it. Don't introduce circular dependencies


