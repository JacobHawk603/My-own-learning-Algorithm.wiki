Welcome to the My-own-learning-Algorithm wiki!

Here you will be abble to learn what is the background of this algorithm.

# Binary Version Space Algorithm (BVSA)

The BVSA algorithm is based on two branches from symbolic paradigm:

* Version Spaces
* OCAT

The idea is focused on create an hypothesis that describes which examples from our data are positives and which are negatives. Version Spaces algorithms achieve this goal creating general and specific hypothesis, those hypothesis follow a lattice order:

* General hypothesis should cover as much examples as it can without cover a negative example
* Specific hypothesis should be less general than the general ones, and must cover at least one positive example of our data.

Usually, when our algorithm reaches a solution where general hypothesis is exactly one level most general than the specific ones, that solution is one of the best models we can get!.

This kind of algorithms are quite esay to understand, but is also common that this kind of programs used to generalize too fast, which means that they will start to accept negative examples due to the generalization, and if that happends, that hypothesis is no longer a solution and must be eliminated.

On the other hand, OCAT algorithms parse data into a binary space, and then, they takes the most important properties from that space and create rules which describes the positive examples from the data.

In order to solve version space's issue, and trying to reach a simpler method for create a concept that describes our data, let's take the idea of Version Space branch, and then, let's use it on the binary space. And that's it! that is the main idea of this algorithm.