#  How does BVSA works?

In this page you will be able to understand more the general idea of this algorithm, Firs of all, I hope you have already taken a look to the main_notebook.ipynb file on the repository, if so, you are interested on learning more about this.

Lets take a look to Version Space branch of symbolic AI. For that, I have to cite Dr. Salvador Godoy Calderón from the Computer Research Center IPN, Mexico. a huge part of the theory that I know about symbolic AI Is thanks to him.

## Candidate Elimination 

This algorithm is part of Version Space branch of symbolic paradigm. It is based on create at least one general and Specific hypothesis. As you have read on Home page, the idea is to specify the general one in order to accept the most examples from our positive cases on the dataset without accepting negative ones. 

Similarly, the specific hypothesis should be generalized enough to accept the positives and reject the negatives. Also, the specific one is smaller than the general one.

### Now, lets talk about the hypothesis format

Lets suppose we have a dataset about birds, and we want to know if that bird can swim, we should know there are a few of them that can do that, such as the ducks, right?

Lets also suppose out dataset provide us information about their peak, color, feather and size.

our dataset has 4 columns and the target column, it means that our hypothesis shall look like this:

<+,+,+,+> -> [target]

<0,0,0,0> -> [target]

This means that the length of the hypothesis is equal to the number of attributes the data posses.

### The First approach to this methods

One of the first approaches to this methodology is the candidate elimination algorithm. It is really simple, the idea is to generalize each attribute from specific hypothesis each time a positive example appears, but if one attribute has already a value there and appears another new one, then that attribute will generalize to "*" with means that this attribute accepts whatever appeared on It. This is not good at all, because that could make it over fit the model to fast! Anyway, we will explore this further.

At the same time specific hypothesis is generalized, we need to check if general hypothesis is currently covering that positive example, if not, then that general hypothesis is no longer util for us. Don't worry, at the first Iteration the general one is also universal, I mean, it accepts everything. But in the case that a negative case appeared, the general hypothesis should be replaced to the minimum specializations of that attribute and we will take all of them but the one that accepts the negative case. 

If the negative is accepted to the specific hypothesis, then we will need to adjust It to reject that example.

That is the main Idea of that algorithm, of course there are a lot of variants which try to solve the generalization issues and much more.

## OCAT branch

On the OCAT branch, the idea is to take the sample and parse it to the binary space, which means we will have the equivalent to that sample but on binary variables.

On categorized data, one of the most useful way to parse to binary space is one hot method, were each value is a column of the binarized dataset. 

Lets continue with our example of the ducks:

we had 4 attributes, one target. Lets imagine that size column has two observed values: small, and high. Color column present values like red and yellow. The last two attributes has only one value for this example.

that means that our 4 columns from the original dataset will be parsed to 6 columns of the values binarized, and is something like this:

peak, feather, size, color -> swim
yes, yes, small, gray
yes, yes, high, white

when we parse this to binary space, the output is something like this with one hot method:

x1, x2, x3_1, x3_2, x4_1, x4_2 -> swim

1,  1,  1,    0,    1,    0

1,  1,  0,    1,    0,    1

Having this on mind, if the binary space is equivalent to the original one, and each value has his own column, then if we apply candidate elimination in order to get a hypothesis, there will be some important thing to notice. 

1. On binary Space no matter if Version Space algorithm generalizes to fast, because, there are only two options per column

2. The result of this binary hypothesis will also be a solution for the original space, but needs to be translated.

3. It's highly possible to have a good hypothesis because It will represent which values from each original attribute shall be or not on the samples.

With all that in mind, the implementation of this two approaches is shown on the main_notebook.ipynb from the main repository.