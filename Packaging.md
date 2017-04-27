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

Now, how do we go about packaging this? To define components (packages), I like to think about a **logical dependency hierarchy**. What do I mean by this? Well, there are certain classes which inevitably be logically dependent on others. For example, power-ups and power-downs are logically dependent that they have a Player to act on, otherwise they won't be of any use - they will just 'be there'. The same goes for Weapon; if we don't have a character we'll have no one to use the weapons, thus we can say that Weapon is logically dependent on Character. **Notice that we don't have a logical dependency the other way around**. A Player can still be useful without a gun, i.e. we could still use a Player to go round and explore the World; Granted - it wouldn't be a very exciting game, but nonetheless possible. 

When we have an idea about the logical hierarchy of our classes, we need to decide granularity of our components. For example, if we were to put Weapon, Armor, PowerUp, and PowerDown in the same package we would have quite coarse granularity, i.e. they are tied to each other and cannot be reused separately easily. For example, we couldn't easily remove the power-ups/downs and play the game only with Weapons/Armor. Instead, it makes more sense have one component _effect_, containing PowerUp and PowerDown-related classes, and one component _gear_, containing Weapon and Armor- related classes. This way, modularity is increased. Let's say that we have a component _character_, containing Player and Enemy-related classes. Both the _effect_ and the _gear_ component are then logically dependent on the _character_ component, as per previous argument. Theoretically, we should now be able to remove either the _effect_ component and/or the _gear_ component and play the game with decreased functionality. However, this is only theoretical, and we'll get to that in a minute.

How do you know when you've hit the right kind of granularity. One method, perhaps a bit naive, is to check if you can come up with a _meaningful_ name for the collection of classes in the package. For example, if we were to put Weapon, Armor, PowerUp, and PowerDown in the same package - what would its name be? I'm having a hard time coming up with a meaningful name to cover all those classes. If we instead split them up, like explained above, the names _effect_ and _gear_ describe their content in a meaningful manner. **If you can find a meaningful collection name you tend to have good granularity**.

Based on the discussions above, we come up with the following package structure, as shown in the figure below. Please not that the red arrows only are there to display the logical dependencies.


![](https://github.com/sebbe33/building-your-first-oop-project/raw/master/examples/packaging/packaging_silly_game.png)


Now, we've considered the case 

## Dealing with dependencies
In the previous section we talked about logical dependencies between packages (components). They are useful for figuring out how to define your packages. However, implementing the code to follow these dependencies can be very tricky. First we have to know what an actual dependency is.

> A dependency from class A to class B is the usage of any method, variable, nested class, or other entities found in class B by class A. That is, if class A uses class B, then class A is dependent on class B.

To implement the packages defined in the previous section, dependencies between classes in different packages should be follow the hierarchical logical dependencies. For example, the PowerUp class may reference the Player class, but the vice versa. In many situations this is unnatural and quite often, we'd like turn the whole dependency hierarchy around. For example, it is natural to think that a Player has PowerUps, not the other way around; that is why we modelled it that way in the domain model. What do we do then?

The simplest way is just to actually turn the logical dependency hierarchy upside down. This way, the dependencies naturally follow the domain model. This is a perfectly valid solution. Packages will still have high cohesion and low coupling, and they are structured in a proper manner. If we do this, we just use the logical dependencies to figure out how to structure our packages, then we forget about them. The most important thing, especially since this is your first project, is that we have non-circular dependencies (e.g. some form of hierarchy), and this satisfies that. It should be fairly easy, by looking at the domain model, how to implement packages this way.

**Why are we so keep on getting hierarchical dependencies?**

