# Domain model

A domain model is a model representing data and behavior of a domain. Note that it's important to differentiate between domain and system. A domain model does not model (the design of) a program, but rather the properties of a domain. What does that mean? First we have to figure out what we mean by _domain_. In this case we can think of the _domain_ as the _problem area_ or the _field_ of your system. For example, if you're creating a bookkeeping system, the domain is naturally accounting. Therefore, you're trying to model required data and behavior **as they apply** in the field of accounting, **not as they would in your bookkeeping system**. This will hopefully become clearer as you read on.

## How do we model a domain?
You have probably already required some basic knowledge in UML (Unified Modeling Language). If not, you should hit youtube for some tutorials. We can model domains through domain model diagrams in UML. You can think of a domain model as a class diagram with all of the programming-specific things removed (remember, I said **model the domain - not the system**). However, we have different names for the components of a domain model, compared to a class diagram. Here are the basic components of a domain model: 

* **Entities** (instead of classes). Entities are objects present in the domain. 
* **Attributes** (instead of variables). Attributes represent data in an Entity. Unlike variables, they do not have any modifiers (private, public etc), and in most cases, their type can be omitted too (to increase readability).
* **Functions**. Functions represent actions that can be performed by an entity. Like attributes, they do not have any modifiers, and types and arguments can often be omitted.
* **Relations**. A relation can exist between two Entities. Relations can be of four types: uni-directional, bi-directional, inheritance, and composition (i.e. containment). _Unless is is obvious why two entities are related, relations should be named_. A relations also has **multiplicities**. A multiplicity is the definition of cardinality, i.e. restricting the amount of elements in a collection. Multiplicities are important in order to validate that you're actually producing a solution valid in the domain.

The following example will demonstrate the basic components of a domain model (components are marked in red).

![](https://github.com/sebbe33/building-your-first-oop-project/raw/master/examples/domain_model/components_of_a_domain_model.png)

The above example is a very domain model for a very simplistic game. As can be seen, the game consists of a world, and in that word we **always** have at least one player, but the maximum number of players are unlimited. Furthermore, each player has zero or one weapon. Notice here that the multiplicities and the type of the relations are important and we can infer certain things about the game by looking at them. For example, the model says that if there exist a weapon, it always belongs to (and is contained by) a Player. Strictly speaking, this means that there cannot be any weapons lying around in the world for a Player to pick up - meaning that a player is either spawned with a weapon or not (pretty stupid game, but still). 

## Things to think about
1. This cannot be stressed enough: **model the domain - not the system**. That is, if you have any programming-specific references in your domain model, you've done wrong. If you see any entities named something along the lines of Menu, View, Controller, DataManager, etc. you have modelled the system - not the domain.
2. If you find yourself wondering what is to be included and not, with regards to level of abstraction, think about how it would be in the real world. For example, in the real word there are no Menus, therefore such an entity should not be included. A useful analogy may be: _how would it work with a paper and a pen, instead of a system?_
3. When it feels like your domain model is nearly finished, go through your requirements (especially your use cases) and make sure that your domain model supports your requirements; That is, all data (and functions) necessary for performing your use cases should be available to store in your domain model. 

## Why do I need this?
Why is this important then? Because it reduces everything you need to think about to a minimum, and then allows you to see that you're actually building that system you set out to, i.e. one that fulfils your requirements; you will develop a deeper understanding of domain. Furthermore, creating a domain model will (potentially) lead you to refined your requirements. Additionally, your domain model will serve as a good basis for your implementation architecture - getting it (more) right from the beginning and saving you some time later on. 

If you get a grasp of the art of modelling you will learn to deal with different layers of abstraction; not only will that be very beneficial when you're implementing your system, it will also make you a better developer.