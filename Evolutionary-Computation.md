Evolutionary Computation
------------------------
* Vast problems can be reduced to relatively simple static decision problems.
* These problems become complex as amount of possible inputs and outputs increase
and further complex when solution needs to adapt to changing problem
* In Addition to this, some problems need the algorithm to search through a huge
number of possible solutions in attempt to find a feasible solution

In these scenarios, evolutionary computation can offer a helping hand.

### Classical computation
* We can solve a typical problem like Traffic light system, using classical computation
methods. 
* The system needs to have a few inputs which can alert it to events such 
as car or pedestrian waiting at junction and the system will manage those and 
correctly change the lights in a way the junction could be used effectively with 
out accidents

### Need for intelligent systems
* But often we will need more intelligent system to handle more complex inputs and
outputs.
* i.e it might be no longer simple or may be even impossible for humans
to program a set of instructions so the machine can correctly map the inputs
to a viable output.
* In such cases, algorithms can be used to harness the computers
processing power to find a solution to the problem.

    ``` eg: Fraud detection system to recognize fraudulent transactions```

By looking at the subtle patterns in input that might be hard for a human to code for,
we can apply evolutionary computation on the problem.

### Why we really need evolutionary algorithms
Evolutionary algorithms are also useful when we humans don't know how to solve 
a problem. Eg: 2006 space mission where NASA was looking for an antenna design
which meets all requirements for the mission. NASA wrote a genetic algorithm which
evolved an antenna design to meet all design constraints.

Another situation can be when the problem is constantly changing, requring an 
adaptive solution.Eg: Stock market predictions

Finally, some problems require searching through a large, possibly infinite
amount of solutions to finally find a best or good enough solution

In conclusion, all evolutionary algorithms can be viewed as search algorithms
which search through set of possible solutions looking for best or fittest solution

### How can we visualize this?
To help visualize, think of this as potential combinations of genes found in an 
organisms genome as candidate solutions.
Biological evolution is great at searching through genetic sequences to find a 
solution which sufficiently suits its environment.

### Evolutionary Computation approaches
Approach: Approach provided by evolutionary computation can be thought of as 
"bottom up" paradigm. i.e when all complexity that emerges from an algorithm 
comes from simple, underlying, rules.

Alternative is "Top Down" Approach which would require all complexity demonstrated
within algorithm to be written by humans.

### Is my problem a good candidate for using evolutionary algorithm?
To identify list of features which make it a good candidate for an 
evolutionary algorithm it needs to fall in to following:

* if problem is sufficiently hard to write code to solve
* human isn't sure of ways to solve the problem
* if problem is constantly changing
* when its not feasible to search through each possible solution
* when a "good enough" solution is acceptable


