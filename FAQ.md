### What is fizbin?
Fizbin is a module for defining, compiling and instantiating finite state machines.
### Why is it called fizbin?
It wasn't taken on npmjs.com. The simple name 'fsm' was already taken. There are a great many node modules containing either the string 'fsm' or 'finite-state-machine'. It turns out not to be such a bad name, since one really could easily use it to implement the fictional game, provided we had all the rules.

### Why is the "behavior" class (class specifying) not a subclass of an fsm?
The state machine instance itself is designed to be a sealed (but inspectable) entity all of whose properties are strictly limited to understanding its current state, and linking it to both its corresponding collaborative task instance and its state machine specification.

The task/collaborator (cannot wait for a better name for this) Is designed to be just what you need in terms of real world glue to respond to fsm input and transitions. Combining these two things confuses the essential state machine from its practical application.

### What is the point of using AOP to generate events for the fsm?
If you try specifying a finite state machine--where it has applicability--the design of the set of states is straightfoward and satisfying. But inventing a special set of event tokens to signify things that can trigger state changes can be much less so, and seem arbitrary. Very often there are events in the real world that in fact need to drive our state machine, and these events can be named for the execution of methods in objects that participate. That produces both a natural set of event names, traces our dependency on these objects by incorporating their class names, and allows the other objects to participate without getting sucked into the abstraction.

### Your AOP calls seem limited and impure. For example you cannot add both before and after advice.
Is that a question? There is more to be gained by doing something limited and simple to cover most cases. The compiler complains if you do something it doesn't like that should be theoretically possible with AOP. Be happy. Besides some limitations can be removed later when proven useful and needed.

### Why don't you use the Observable/Observer pattern instead of AOP?
It is totally available to be used where it is more appropriate, particularly for objects that already broadcast updates as they are currently designed. But the AOP solution does not even require that the objects are themselves inherently observable.

### Why are timers integrated into the system? Doesn't that complicate the fsm?
You can use any number of unintegrated timers into the system. But state managed timers is natural, since time-based events are natural. It eliminates a lot of extra code to have a standardized, debugged timer management in the state machine.

### Why should I code anything to a state machine? It seems unfamiliar and complicated to me.

You are effectively creating state machines now, willingly or unwillingly. But your state machines are implicit and effectively distributed throughout your code, so the total set of states (intended or otherwise), and possible ways of transitioning between them is very hard to divine and debug.

It may be very familiar to embed effectively unnamed, buggy, messy states directly in your code that grow organically and become progressively more obtuse and diffuse throughout the code over time. This gets particularly bad given the dynamic nature of javascript.

#### Haim's Law of Code Dynamics
There is an inverse relation between the dynamism of the code and the dynamism of the language. (Dynamic behavior notwithstanding.)

The goal here is to make the implied explicit, run time into compile time, and make changing state machines with changing requirements a more obvious process.

## Practical
### How expensive is an fsm instance in terms of instantiation time and memory?
Minimal, everything is shared excepted for instance specific variables and the instances pointer to its current state. Javascript objects don't get any cheaper. There is a 'compile-time' cost incurred for each unique state machine description, irrespective of the many instances that run it.

## Gotchas
### Can't the state machine be made to blow up due to recursive effect of the task/collaborator generating events that cause a circular repeated state change?
Yes there is, in theory. But in practice most of our state changes are related to asynchronous events such as request returns and timeouts that prevent this. Some work, when demonstrably needed, can be added to addd in detecting recursive explosions as early and clearly as possible.

My Actionscript implementation has an anti-recursion measure that will be ported back to javascript.


## Clarifications
### Does the initial state trigger the state entry function?
No. These functions are only triggered by a transition from one state to another, or transitioning within the same state.

### How do I differentiate between entering a state from a different state, and event which essentially resets the state? (For example, the SecurityLight motion detector, resets to the on state)
The enter and exit functions have parameters that specify the previous and next state of the transition. Comparing these two parameters differentiates between a true state 'change' and a state 'reset' (which can be reused to reset state-based timers). This for now is simpler than providing more hooks to distinguish the cases.

### Do the default enter,exit,extra functions also get automatically invoked when they are overridden for a particular state?
No. Currently you must manually call them yourself, where appropriate.
