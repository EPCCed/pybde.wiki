## Introduction

Binary Delay Equations (BDEs) can be used to model a variety of problem.  ```pybde``` allows
to you write binary delay equations models in Python and simulate them.

## Install pybde

```pybde``` requires Python 3.  

You can install `pybde` using `pip`:

```
pip install pybde
```

## Writing and simulating a model

The first model we will simulate has a single variable and a single delay.  The single equation 
for the model is:

x(t) = NOT x(t-τ)

where τ is the delay and in our example τ = 1.

To implement this model we must write a function that when given the state of the model's
variables at each of the time delays returns the state of the model's variables at the current time.
The argument to this function is a list of lists.  If the argument is called `z` then z[i][j] contains
the state of the _j_th variable at the _i_th delay.




