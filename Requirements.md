# Requirements
Sigh... Boring stuff, right? Well, that might be the case but they are vital to the success of your project. Requirements serve many purposes, although some of the more important ones are:
* helping you to go from the abstract project ideas in your head, to something concrete and formal on paper. In doing so they
* force you to investigate what is feasible to create, thus refining your original ideas and narrowing your project's scope.
* Serve as a basis of communication between team members, and customers, by establishing a commonly-understood dictionary.
* Serve as the basis for any contractual obligations you might undertake.


## What is a requirement?
There are many ways to define a requirement. Without diving into specifics we can think of a requirement as **a formally documented description of a capability which is to be realized by a product or a system**. In layman's terms: we textually describe features (and other capabilities) which are to be implemented in our final software product.

## What are we interested in by sating a requirement
We are interested in describing **what is to be implemented** and what our final product should contain and adhere to. Requirements are often written in a [Software Requirement Specification (SRS)](https://en.wikipedia.org/wiki/Software_requirements_specification; You can such a specification as the minimal capabilities required by the finished product to be considered as complete. To be more concrete: Imagine that you have written a requirement specification and you send it, along with a lump of money, to a cheap consultancy firm which is to develop your product based on your specification. What you will get back is the minimal product that adheres to your specification. If you, for example, forgot to put in a requirement that 'a user should be able to log out' (but you did put in that 'a user should be able to log in'), then the cheap consultancy firm will not have implemented a log-out functionality.

Now, the above example might lead you to think that you must specify every little detail about your system, and that should not be the case. The level of detail in your requirements, and the amount/coverage of your requirements depend on the situation. Are you dealing with cheap consultancy firms? If so, your requirements should perhaps be more detailed and cover every functionality you need. Are you in a situation where there exist close collaborations between customers and developer teams? If so, then it might not be necessary to be as detailed as in the prior case, but you should still get the essentials down on paper. You must evaluate the how well common sense applies on your situation. Here's a relatively easy way to describe this in such a way that a programmer would understand it:

``` 
public Project getProjectResult() {
    return requirementSpecification.implement() + commonSense.apply();
}
```

On that note, we said earlier that we want to describe _what_ is to be implemented. In some situations we might also want to describe _how_ things are to be implemented. This applies in cases where you have crystal-clear picture of the final solution. For example, you might create a mock-up (sketch) of a graphical user interface (GUI) and say that it is a requirement that the final product has the same look, because you are absolutely sure that you want it that way. The problem with saying how requirement are to be implemented is that it limits the possibilities of implementation. The developers who implement your GUI are set on making it look exactly as in your mock-up, meaning that they could miss out on potential improvements; or they might have to do a lot of extra work just to make it conform to your requirement. If you do specify how something should be done (in detail), there should be a good reason for it, and here again the common-sense factor comes in. Who are the developers? Are they trustworthy to take design decisions? In your case, I imagine that the developers are you and your close team members, and thus the 'how' part might be unnecessary in cases where you do not explicitly want to communicate how something should be done.

## Different Types of Requirements
There are different types of requirement, and requirements can be specified at different layers of abstraction (such as the case with the mock-up described earlier). As this is your first project, the definitions of the layers of abstractions are less important. However, you need to be aware of the different types of requirements. We say that there are two types of requirements: Functional and Non-functional requirements.

### Functional Requirements
Functional requirements are requirements specifying functionality of a system. Functional requirements can be specified in many different formats. The most common format is probably in plain text format, for example:


> ID: **REQ1**.  
Description: A system administrator should be able to deactivate a user's account.  
Purpose: In order to block access a user's access while the user is under investigation.


The above example is fairly simplistic, yet straightforward. It tells us the essential things we need to know: what should implemented (but now how), and why this functionality is needed. Note that it's important to specify the purpose; by doing so, you give more insight to the developers implementing the functionality, meaning that they have more information of the intended purpose of use, meaning that the outcome will be better. It is also important to assign a unique identifier (e.g. REQ1 in the example above) to every requirement. This is needed for inter-references between requirements. For example, you can specify that the requirement REQ1 is dependent on another requirement REQ4 - "A system administrator should be able to login", meaning that a system administrator must be able to login before he can deactivate users' accounts.

Now, the above textual format should be enough for your first project. You should, however, be aware that there are several other formats for specifying functional requirements, each with their pros and cons. You can, for example, specify that use cases should be functional requirements. For more formats of specifying functional requirements, see the material in [Further Reading](#FurtherReading).

### Non-Functional Requirements (A.K.A Quality Requirements)
While functional requirements specify concrete functionalities, Non-Functional requirements (also known as Quality Requirements) specify how functionalities should perceived, i.e. the quality of the implemented functionalities (hence the name _Quality Requirements_). This might sound very abstract, and that's because it is. In layman's terms you can thing of functional requirements as describing the existens of functionality (it either exists or it doesn't) and non-functional requirements as how well the implemented functionality adheres to different quality aspects. One such quality aspect, for example, is usability. 

Usability is an abstract concept. Having a non-functional requirement saying "The system should be user-friendly" is not a requirement. Why? Because it's ambiguous and not testable. It is rather a goal than a requirement. So how do make such a concept tangible? We need to have a scale of measuring usability. Let's say that such a scale is the number of mouse clicks taken to navigate to certain functionality, then we could have a non-functional requirement saying (continuing from the example above):

> ID: **NFR1**.  
Description: Deactivating a user should require a novice user no more than 10 mouse clicks.
Purpose: In order to ensure easy operation of administrative duties.

The number of mouse clicks is not an absolute measurement of usability, we might need other scales as well. Another might be the amount of novice users who can navigate to certain functionality within a certain amount of time. 

> ID: **NFR2**.  
Description: 8 of 10 novice users should be able to navigate to their profile settings within 20 seconds, given normal operating conditions.
Purpose: In order to ensure easy operation when requiring profile changes.

The important thing to keep in mind is to write tangible requirements. We do this by defining a scale, but we can also define a subject - that's why we write "**novice** user", instead of just "user", meaning that the user testing whether this requirement is met. This is important, because if we have a subject in mind, we can compensate for that subject. For example, will probably require a novice user more clicks (and thus time) to navigate to their profile. We might be able to reduce this time by putting easy-to-find shortcuts. Had we instead specified the subject as an 'expert user', this would have been completely unnecessary. Note also, that all non-functional requirements do not require a subject, but since usability is perceived by a user it makes sense to include a subject.

Other quality aspects include Security, Maintainability, Efficiency, Compatibility, etc. For an relatively easy-to-understand quality model, see [ISO/IEC 9126](https://en.wikipedia.org/wiki/ISO/IEC_9126).

## What Makes A Good Requirement?
There are several criteria for what makes a good requirement. Here are some of the more essential ones:
1. Unambiguous - is should be very clear what every part of the requirement entails. 
2. Testable - every requirement must be verifiable, meaning that they must be testable.
3. Consistent - a requirement should not contradict another requirement.
4. Necessary - a requirement should reflect a need.

One particular thing to watch out for is a **non-atomic** requirement. An example of a non-atomic requirement might be:
> REQ1 The system shall support the user to logging in, updating his profile, updating his status, posting to his feed, and logging out.

Now, the main problem with the above requirement is that it is very hard to see that it's met - the testability is low and the requirement is ambiguous. For the requirement to be met, all of the above tasks must function properly; If there is something wrong with on of them, the whole requirement is not met. Furthermore, the requirement does not state whether these tasks must be performed in that order, or if they shall function independently (in a different order). Does the requirement mean that all of these tasks must be executed every time the user wants to perform just one of them? You see, non-atomic requirements bring up a lot of questions. The better thing to do is to split them up into several **atomic** requirements:
> REQ1 The system shall support the user to logging in

> REQ2 The system shall support the user updating his profile

> REQ3 The system shall support the user updating his status

> ...

This way, it is much clearer what is required.

## Further Reading
This was just a brief introduction of software requirements. There are lots more learn. For a more comprehensive overview of the Requirements Engineering field, you might want to have a look at [Software Requirements: Styles and Techniques. Soren Lauesen, Addison-Wesley, 2002](http://www.itu.dk/people/slauesen/SorenReqs.html).

I also uploaded an [example of a Software Requirement Specification](https://github.com/sebbe33/building-your-first-oop-project/blob/master/examples/System%20Requirements%20Specification.pdf) , created by students in a requirements engineering course. Here you will find some examples of how to write requirements.
