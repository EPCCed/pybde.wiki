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

This will display the following plot showing the state of the variable
over the duration of the simulation.

[[images/one_variable_one_delay_output.png]]

## Multiple variables and delays

In this example our model will contain two variable and two delays.  The model
equations are:

x1(t) = x2(t-τ1)

x2(t) = NOT x1(t-τ2)

where x1 and x2 are the model variables, t is time, and τ1 and τ1 are the time delays.
In this example example τ1 = 1 and τ2 = 0.5.

We implement this model with the following function.  Note that the first index 
specifies the delay and the second index specifies the variable.  Here we have
explicitly named index variables so the code looks more like the equations
expressed above.

```
def my_two_variable_model(z):
    x1 = 0
    x2 = 1
    tau1 = 0
    tau2 = 1
    return [z[tau1][x2], not z[tau2][x1]]
```

We wish to start the simulation at t=2 with input states until this point as shown below:

[[images/two_variables_input.png]]

So we specify the input times and states as:

```
input_times = [0, 1, 1.5]
input_states = [ [True, True], [True, False], [False, False] ]
```

So the full simulation is run with the following code:

```
from pybde import BDESolver

def my_two_variable_model(z):
    x1 = 0
    x2 = 1
    tau1 = 0
    tau2 = 1
    return [z[tau1][x2], not z[tau2][x1]]

def main():
    input_times = [0, 1, 1.5]
    input_states = [ [True, True], [True, False], [False, False] ]
    delay_parameters = [ 1, 0.5 ]
    start_time = 2
    end_time = 6

    my_bde_solver = BDESolver(my_two_variable_model, delay_parameters,  input_times, input_states)
    my_bde_solver.solve(start_time, end_time)
    my_bde_solver.show_plot(variable_names=['x1','x2'])

if __name__ == "__main__":
    main()

```

This will display the following plot showing the state of the variables
over the duration of the simulation.  Note how the optional argument
`variable_names` has been passed to the `show_plot` function to specify
the labels for the variables.

[[images/two_variables_output.png]]

## When does a simulation start?

When specifying input switch points and start times it is important to 
understand the subtle differences between when the start time corresponds
to a input switch point or not.

If the simulation start time is later than the last input switch point
then the simulation with calculate the variable states at the start time
and hence the states could change at this time.

If the simulation start time is equal to the last input switch point
then the simulation will not calculate the variable state at the start time
but will do so at the next possible switch point after the start time.

To illustrate the difference consider running the two variables, two delay
model used above with a start time of t=1.5 rather than t=2 as used above.
In this case the input switch points contains the start time so the next
possibility for change is actually at t=2 and hence the simulation output
will be identical to the one shown above. Note that in this situation the
output does not match the equations from t=1.5 until t=2.  As an example,
the output for x1 at t=1.6 is False while the output for x2 at t=0.6 is 
True.  This does not conform to the equation for x1.

If however, the simulation is started at t=1.6 the the output is very
different.  The simulation will evaluate the state of the variables at
the start time and change their state to conform to the equations and
hence produce the simulation show here:

[[images/two_variables_start_at_1.6.png]]


## Forced inputs

## Obtaining the result data


## Convenience functions


## Plotting results









