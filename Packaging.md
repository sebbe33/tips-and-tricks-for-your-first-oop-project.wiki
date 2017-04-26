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

Using package-by-feature (if done right) may result in higher cohesion and lower coupling than using package-by-layer, especially as your application grows large. Since all feature-related code is contained within one package, the entire feature implementation, i.e. not only the model, may more easily be reused or removed. The drawback is that it may be hard to find suitable feature and manage dependencies between them, and if not done properly the whole thing might end up looking like a spider web.

## Defining Suitable Packages
No matter if you're using package-by-layer or package-by-feature you will at some point be faced with the problem of defining suitable packages, i.e. **what to include where?**