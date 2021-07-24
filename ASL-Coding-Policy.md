# Overview

When programming, our main goals are:
1. To obtain correct results
2. To minimize the development time

The present document outlines a policy aimed at attaining these goals. 

# General Programming Best-Practices

We adhere to the general principles of good and healthy coding known by any experienced programmed. Those that do not abide by these principles will experience extremely long debugging time, difficulties to collaborate with others, and will not be sure that their results are correct.

* [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) principle

* The code must be modular, organized in classes and small functions. As a rule of thumb, a function should not exceed the size of one screen.   
 These classes and functions should be as reusable and general as possible. However, this does not mean that you need to implement functionality that you do not need. You may design the interface of the function to be sufficiently general to accommodate future usage and, in case that the invoking code requires more general functionality than you implemented, raise a NotImplementedError. In this way, you can extend the function in the future without having to modify outer code.

# Defensive Programming

# Code Organization