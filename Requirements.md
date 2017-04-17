# Requirements
Sigh... Boring stuff, right? Well, that might be the case but they are vital to the success of your project. Requirements serve many purposes, although some of the more important ones are:
* helping you to go from the abstract project ideas in your head, to something concrete and formal on paper. In doing so they
* force you to investigate what is feasible to create, thus refining your original ideas and narrowing your project's scope.
* Serve as a basis of communication between team members, and customers, by establishing a commonly-understood dictionary.
* Serve as the basis for any contractual obligations you might undertake.


## What is a requirement?
There are many ways to define a requirement. Without diving into specifics we can think of a requirement as **a formally documented description of a capability which is to be realized by a product or a system**. In layman's terms: we textually describe features (and other capabilities) which are to be implemented in our final software product.

## What are we interested in by sating a requirement
We are interested in describing **what is to be implemented** and what our final product should contain and adhere to. Requirements are often written in a [Software Requirement Specification (SRS)](https://en.wikipedia.org/wiki/Software_requirements_specification) and specification like this as the minimal capabilities required by the finished product to be considered as complete. To be more concrete: Imagine that you have written a requirement specification and you send it, along with a lump of money, to a cheap consultancy firm which is to develop your product based on your specification. What you will get back is the minimal product that adheres to your specification. If you, for example, forgot to put in a requirement that 'a user should be able to log out' (but you did put in that 'a user should be able to log in'), then the cheap consultancy firm will not have implemented a log-out functionality.

Now, the above example might lead you to think that you must specify every little detail about your system, and that should not be the case. The level of detail in your requirements, and the amount/coverage of your requirements depend on the situation. Are you dealing with cheap consultancy firms? If so, your requirements should perhaps be more detailed and cover every functionality you need. Are you in a situation where there exist close collaborations between customers and developer teams? If so, then it might not be necessary to be as detailed as in the prior case. You must evaluate the how well common sense applies on your situation.
Here's a relatively easy way to describe this in such a way that a programmer would understand it:

``` 
public Project getProjectResult() {
    return requirementSpecification.implement() + commonSense.apply();
}
```

On that note, we said earlier that we want to describe _what_ is to be implemented. In some situations we might also want to describe _how_ things are to be implemented. This applies in cases where you have crystal-clear picture of the final solution. For example, you might create a mock-up (sketch) of a graphical user interface (GUI) and say that it is a requirement that the final product has the same look. The problem with saying how requirement are to be implemented is that it limits the possibilities of implementation. The developers who implement your GUI are set on making it look exactly as in your mock-up, meaning that they could miss out on potential improvements; or they might have to do a lot of extra work just to make it conform to your requirement. If you do specify how something should be done (in detail), there should be a good reason for it, and here again the common-sense factor comes in. Who are the developers? Are they trustworthy to take design decisions? In your case, I imagine that the developers are you and your close team members, and thus the 'how' part might be unnecessary in cases where you do not explicitly want to communicate how something should be done.
 
## What Makes A Good Requirement?
There are several criteria for what makes a good requirement. Here are some of the more essential ones:
1. Unambiguous - is should be very clear what every part of the requirement entails. 
2. Testable - every requirement must be verifiable, meaning that they must be testable.
3. Consistent - a requirement should not contradict another requirement.
4. Necessary - a requirement should reflect a need.

One particular thing to watch out for is **non-atomic** requirement. An example of a non-atomic requirement might be:
> REQ1 The system shall support the user to logging in, updating his profile, updating his status, posting to his feed, and logging out.

Now, the main problem with the above requirement is that it is very hard to see that it's met - the testability is low and the requirement is ambiguous. For the requirement to be met, all of the above tasks must function properly; If there is something wrong with on of them, the whole requirement is not met. Furthermore, the requirement does not state whether these tasks must be performed in that order, or if they shall function independently (in a different order). Does the requirement mean that all of these tasks must be executed every time the user wants to perform just one of them? You see, non-atomic requirements bring up a lot of questions. The better thing to do is to split them up into several **atomic** requirements:
> REQ1 The system shall support the user to logging in

> REQ2 The system shall support the user updating his profile

> REQ3 The system shall support the user updating his status

> ...

This way, it is much clearer what is required.

## Different Types of Requirements

### Functional Requirements

### Non-Functional Requirements (A.K.A Quality Requirements)