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

where x is the model variable, t is time, and τ is the time delay.  In our example τ = 1.

To implement this model we must write a function that when given the state of the model's
variables at each of the time delays returns the state of the model's variables at the current time.
The argument to this function is a list of lists.  If the argument is called `z` then `z[i][j]` contains
the state of the _j_ th variable at the _i_ th delay (note that indexing starts from 0).

So in this case we can write our model in the following function:

```
def my_model(z):
   return [ not z[0][0] ]
```

To simulate this model we must provide:
* the state of the variables at time t=0 and at any other switch points before the start of the simulation,
* the time delays,
* the start time for the simulation, and
* the end time for the simulation.

Our model has only one variable and we will specify its value only at t=0 so the input states and input
times will be:

```
input_states = [ [True] ]
input_times = [ 0 ]
```

We only have a single delay parameter in this model and its value is 1 so the delay_parameters list is:
```
delay_parameters = [ 1 ]
```

The start time of our simulation will be t=1 and the end time will be t=5:
```
start_time = 1
end_time = 5
```

Note that the start time must be greater than or equal to the maximum delay parameter.

Putting this altogether gives:

```
from pybde import BDESolver

def my_model(z):
    return [ not z[0][0] ]

def main():
    input_states = [ [True] ]
    input_times = [ 0 ]
    delay_parameters = [ 1 ]
    start_time = 1
    end_time = 5

    my_bde_solver = BDESolver(my_model, input_times, input_states, delay_parameters)
    my_bde_solver.solve(start_time, end_time)
    my_bde_solver.show_plot()

if __name__ == "__main__":
    main()

```

This will display the following plot:

[[images/one_variable_one_delay_output.png]]

## Multiple variables and delays


## Forced inputs

## Obtaining the result data


## Convenience functions


## Plotting results









