# Domain model

A domain model is a model representing data and behavior of a domain. Note that it's important to differentiate between domain and system. A domain model does not model (the design of) a program, but rather the properties of a domain. What does that mean? First we have to figure out what we mean by _domain_. In this case we can think of the _domain_ as the _problem area_ or the _field_ of your system. For example, if you're creating a bookkeeping system, the domain is naturally accounting. Therefore, you're trying to model required data and behavior **as they apply** in the field of accounting, **not as they would in your bookkeeping system**. This will hopefully become clearer as you read on.

## How do we model a domain?
You have probably already required some basic knowledge in UML (Unified Modeling Language). If not, you should hit youtube for some tutorials. We can model domains through domain model diagrams in UML. You can think of a domain model as a class diagram with all of the programming-specific things removed (remember, I said **model the domain - not the system**). However, we have different names for the components of a domain model, compared to a class diagram. Here are the basic components of a domain model: 

* **Entities** (instead of classes). Entities are objects present in the domain. 
* **Attributes** (instead of variables). Attributes represent data in an Entity. Unlike variables, they do not have any modifiers (private, public etc), and in most cases, their type can be omitted too (to increase readability).
* **Operations**. Operations represent actions that can be performed by an entity. Like attributes, they do not have any modifiers, and types and arguments can often be omitted.
* **Relations**. A relation can exist between two Entities. Relations can be of four types: uni-directional, bi-directional, inheritance, and composition (i.e. containment). _Unless is is obvious why two entities are related, relations should be named_. A relations also has **multiplicities**. A multiplicity is the definition of cardinality, i.e. restricting the amount of elements in a collection. Multiplicities are important in order to validate that you're actually producing a solution valid in the domain.

The following example will demonstrate the basic components of a domain model (components are marked in red).

![](https://github.com/sebbe33/building-your-first-oop-project/raw/master/examples/domain_model/components_of_a_domain_model.png)

The above example is a very domain model for a very simplistic game. As can be seen, the game consists of a world, and in that word we **always** have at least one player, but the maximum number of players are unlimited. Furthermore, each player has zero or one weapon. Notice here that the multiplicities and the type of the relations are important and we can infer certain things about the game by looking at them. For example, the model says that if there exist a weapon, it always belongs to (and is contained by) a Player. Strictly speaking, this means that there cannot be any weapons lying around in the world for a Player to pick up - meaning that a player is either spawned with a weapon or not (pretty stupid game, but still). 

By including certain operations, such as `jump()` and `shoot()` we can infer that this is some sort of shooter game where players can shoot on each other and they have the ability to jump. We could also have included an operation `move()` to make it clear that players can move in the word, however I chose to exclude this since it seemed trivial.


## When to use inheritance?
There are several reasons for using inheritance in domain models. Compared to the use of inheritance in an implementation, inheritance tend to have more of a symbolic meaning in a domain model; That is, you should not think in programming terms and optimize storage and etc. by introducing parent entities (e.g. the eqvivalent of abstract base classes). Instead, inheritance should be used to symbolize that two or more entities can be generalized and share some common properties, either in how they are used or that they share physical properties (e.g. attributes or operations). Furthermore, inheritance should also be used to strengthen constraints. With that in mind, here is one example of when inheritance can be used to simplify, constrain, and contribute to a greater understanding.

### Example - Common Properties
Sticking with the domain model of the rather silly game, introduced above, we now introduce Enemies into our domain. Furthermore, we also add the ability for a player to duck. In a first attempt we produce this model:

![](https://github.com/sebbe33/building-your-first-oop-project/raw/master/examples/domain_model/inheritance_example_1_before.png)

Although the first attempt contains everything we want, it suffers from redundancy and lack of constrains. As can be seen, both Player and Enemy share the `healthPoints` attribute and the `jump()` operation. This is a first clue that we should use introduce a parent entity which contains the shared properties. But remember what I said, does it make sense to introduce a parent entity? In this case, yes, and the reason is that it makes sense to think about Player and Enemy as _Characters_ - they both are, in fact, characters and share common properties in real life (if they would've existed in real life). As an analogy, think of real-life war. You are a solider (Player) and you are fighting other enemies who are also soldiers. Both you and your enemies are human beings (hopefully at least), but you have different skills. You might have learned to jump (Player) whereas your Enemy has not. The point is, there are many times when we want to refer to both you and your enemies as one entity - that becomes Character.

Another flaw in the first attempt is the lack of constraints between Weapon and Player, Enemy. Before we introduced Enemy, we had a relation that stated that a weapon always belongs to exactly 1 Player. Now, we have that a weapon might belong to (be associated with) either an Enemy or a Player, or none, or both at the same time. Cleary this is not what we want. By introducing a parent entity Character, we can say that a Character has zero or one weapon, and that a weapon belongs to, and is contained by, Character. Thus, we keep the constraint that a weapon belongs to, exclusively, either a Player or an Enemy. Below is the second attempt, containing the changes discussed.

![](https://github.com/sebbe33/building-your-first-oop-project/raw/master/examples/domain_model/inheritance_example_1_after.png)

Notice how we have separate relations between World - Player, and World - Enemy. The reason for this is that if we were to have a relation between World - Character, which would be the natural thing to do, we would not keep the constrain that there needs to be at least 1 Player and 1 Enemy in the world

## A relation can replace unnecessary entities
When adding new items to a domain model it is often natural to think in terms of adding another entity. However, there are situations where an additional relation, or (re)naming a relation can be a much more effective approach. First, let me say that it is completely acceptable to have more than one relation between two entities (because not everyone is aware of this). Now, lets look at a situation where relations can replace new entities.

## Things to think about
1. This cannot be stressed enough: **model the domain - not the system**. That is, if you have any programming-specific references in your domain model, you've done wrong. If you see any entities named something along the lines of Menu, View, Controller, DataManager, etc. you have modelled the system - not the domain.
2. If you find yourself wondering what is to be included and not, with regards to level of abstraction, think about how it would be in the real world. For example, in the real word there are no Menus, therefore such an entity should not be included. A useful analogy may be: _how would it work with a paper and a pen, instead of a system?_
3. When it feels like your domain model is nearly finished, go through your requirements (especially your use cases) and make sure that your domain model supports your requirements; That is, all data (and operations) necessary for performing your use cases should be available to store in your domain model. 

## Why do I need this?
Why is this important then? Because it reduces everything you need to think about to a minimum, and then allows you to see that you're actually building that system you set out to, i.e. one that fulfils your requirements; you will develop a deeper understanding of domain. Furthermore, creating a domain model will (potentially) lead you to refined your requirements. Additionally, your domain model will serve as a good basis for your implementation architecture - getting it (more) right from the beginning and saving you some time later on. 

If you get a grasp of the art of modelling you will learn to deal with different layers of abstraction; not only will that be very beneficial when you're implementing your system, it will also make you a better developer.