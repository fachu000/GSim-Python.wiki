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

The following is the most important rule that we need to follow: **Our code should either return a correct result or raise an error.**

Consider the following example:
```python

A = np.random.random((4,5))
x = np.random.random((5,))
def residual(b):
    return np.linalg.norm(A@x-b)

print(residual( np.ones((4,1)) ))  # output = 3.3187837978733326
print(residual( np.ones((4,)) ))   # output = 1.6593918989366663

```
Here, the user of function `residual` obtains two different results. The first one is wrong, the second one is correct. Since it is very likely that the user may sooner or later invoke this function in the first (incorrect) way, the way the `residual` must be coded is, for example, 

```python
def residual(b):
    assert b.ndim == 1
    return np.linalg.norm(A@x-b)
```
which raises an error if the function is invoked incorrectly. A good practice in general is to write **input checks** in the functions that we code. This does not mean that we need to check everything all the time but, when debugging, if you find that an error was caused inside a function because the arguments were not passed properly, just add an input check to easily locate a similar error in the future and save debugging time. 

A common source of errors is when the user passes the parameters in an inappropriate order. Consider the function
```python
def rx_power(tx_power, distance, wavelength, gain_tx, gain_rx):
    return tx_power + gain_tx + gain_rx - 20*np.log10(4*np.pi*distance/wavelength)
```
If, instead of typing `rx_power(120, 30, 0.1, 1, 1)`, the user types `rx_power(120, 0.1, 30, 1, 1)`, the result will be incorrect and no error will be raised. A safer way of invoking this function would therefore be `rx_power(distance=30, tx_power=120, wavelength=0.1, gain_rx=1, gain_tx=1)`.

# Readability

Readable code is easy to 
* understand
* debug
* read by other people, in particular collaborators
* maintain

Think that you will be reading functions and classes that you coded weeks or months before. If you need to spend several hours trying to find out what they do, your development time will unnecessarily increase. Besides, it is likely that you do not fully understand its functionality and details. 

Several crucial aspects are outlined below:

## Documentation

When we are beginners, we usually jump into writing code before thinking much. At some point, we all said "one day, when I have time, I will document this code". But, as we know, that day never came for any, or at least most, of our projects. 

The above view embodies what could be termed the "barbarian" style: we first code and then we write about what we coded. However, as common sense suggests, most of the times it is preferable to first think and then do. We first design a house, then we build it. 

- Variable naming 

Proper variable naming saves from plenty of trouble. For example, in `rx_power` above, the user may pass the arguments in natural units, while the function expects them to be in dB-units. This can lead to wrong results. A way of reducing the probability of these mistakes is by naming the variables in such a way that they accurately convey their meaning, for example:
```python
def rx_power(tx_dbpower, distance, wavelength, tx_dbgain, rx_dbgain):
    return tx_dbpower + tx_dbgain+ rx_dbgain - 20*np.log10(4*np.pi*distance/wavelength)
```

prefixes...

# Code Organization

Configuration vs. code