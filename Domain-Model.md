# Domain model

A domain model is a model representing data and behavior of a domain. Note that it's important to differentiate between domain and system. A domain model does not model (the design of) a program, but rather the properties of a domain. What does that mean? First we have to figure out what we mean by 'domain'. In this case we can think of 'domain' as the 'problem area' or the 'field' of your system. For example, if you're creating a bookkeeping system, the domain is naturally accounting. Therefore, you're trying to model required data and behavior **as it applies** in the field of accounting, **not as it would in your bookkeeping system**. This will hopefully become clearer as you read on.

## How do we model a domain?
You have probably already required some basic knowledge in UML (Unified Modeling Language). If not, you should hit youtube for some tutorials. We can model domains through domain model diagrams in UML. You can think of a domain model as a class diagram with all of the programming-specific things removed (remember I said, model the domain - not the system). However, we have different names for the components of a domain model, compared to a class diagram. Here are the components of a domain model: 

* **Entities** (instead of classes). Entities are objects present in the domain. 
* **Attributes** (instead of variables). Attributes represent data in an Entity. Unlike variables, they do not have any modifiers (private, public etc), and in most cases, their type can be omitted too (to increase readability).
* **Functions**. Functions represent actions that can be performed by an entity. Like attributes, they do not have any modifiers, and types and arguments can often be omitted.
* **Relations**. A relation can exist between two Entities. Relations can be of three types: uni-directional, bi-directional, and composition (i.e. containment). _Unless is is obvious why two entities are related, relations should be named_. A relations also always have a **multiplicity**. A multiplicity is the definition of cardinality, i.e. restricting the amount of elements in a collection. Multiplicities are important in order to validate that you're actually producing a solution valid in the domain.



Why is this important then? Because it reduces everything you need to think about to a minimum, and then allows you to see that you're actually building that system you set out to, i.e. one that fulfils your requirements. Furthermore, creating a domain model will maybe lead you to refined your requirements.