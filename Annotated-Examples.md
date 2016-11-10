## Carwash (_[source](http://simpy.readthedocs.io/en/latest/examples/carwash.html)_)

```py
"""
Carwash example.

Covers:

- Waiting for other processes
- Resources: Resource

Scenario:
  A carwash has a limited number of washing machines and defines
  a washing processes that takes some (random) time.

  Car processes arrive at the carwash at a random time. If one washing
  machine is available, they start the washing process and wait for it
  to finish. If not, they wait until they an use one.

"""
import random
import simpy


RANDOM_SEED = 42
NUM_MACHINES = 2  # Number of machines in the carwash
WASHTIME = 5      # Minutes it takes to clean a car
T_INTER = 7       # Create a car every ~7 minutes
SIM_TIME = 20     # Simulation time in minutes


class Carwash(object):
    """A carwash has a limited number of machines (``NUM_MACHINES``) to
    clean cars in parallel.

    Cars have to request one of the machines. When they got one, they
    can start the washing processes and wait for it to finish (which
    takes ``washtime`` minutes).

    """
    def __init__(self, env, num_machines, washtime):
        self.env = env
        # Define Resource `machine` with a capacity of `num_machines`
        self.machine = simpy.Resource(env, num_machines)
        self.washtime = washtime

    def wash(self, car):
        """The washing processes. It takes a ``car`` processes and tries
        to clean it."""
        # Suspend execution for `self.washtime` ticks
        yield self.env.timeout(self.washtime)
        print("Carwash removed %d%% of %s's dirt." %
              (random.randint(50, 99), car))


def car(env, name, cw):
    """The car process (each car has a ``name``) arrives at the carwash
    (``cw``) and requests a cleaning machine.

    It then starts the washing process, waits for it to finish and
    leaves to never come back ...

    """
    print('%s arrives at the carwash at %.2f.' % (name, env.now))
    with cw.machine.request() as request:
        # Suspend execution until a `machine` is available
        yield request

        print('%s enters the carwash at %.2f.' % (name, env.now))

        # Add `cw.wash(name)` to the simulation environment (`env`) and invoke it
        # Suspend execution until `cw.wash(name)` resolves
        yield env.process(cw.wash(name))

        print('%s leaves the carwash at %.2f.' % (name, env.now))


def setup(env, num_machines, washtime, t_inter):
    """Create a carwash, a number of initial cars and keep creating cars
    approx. every ``t_inter`` minutes."""
    # Create the carwash
    carwash = Carwash(env, num_machines, washtime)

    # Create 4 initial cars
    for i in range(4):
        # Add `car(...)` to the simulation environment (`env`) and invoke it
        env.process(car(env, 'Car %d' % i, carwash))

    # Create more cars while the simulation is running
    while True:
        # Suspend execution until `env.timeout` emits an event, which it will do
        # after `random.randint(t_inter - 2, t_inter + 2)` ticks
        yield env.timeout(random.randint(t_inter - 2, t_inter + 2))
        i += 1
        # Add `car(...)` to the simulation environment (`env`) and invoke it
        env.process(car(env, 'Car %d' % i, carwash))


# Setup and start the simulation
print('Carwash')
print('Check out http://youtu.be/fXXmeP9TvBg while simulating ... ;-)')
random.seed(RANDOM_SEED)  # This helps reproducing the results

# Create an environment and start the setup process
env = simpy.Environment()
# Add `setup(...)` to the simulation environment (`env`) and invoke it
env.process(setup(env, NUM_MACHINES, WASHTIME, T_INTER))

# Run the simulation for `SIM_TIME` ticks
env.run(until=SIM_TIME)
```

### Terms

Term | Description
--- | ---
Environment | <p>The sandbox in which the simulation exists and runs</p><ul><li>Tracks time via `now`</li><li>Supports real-time simulation through `RealtimeEnvironment`</li></ul>
env process (simpy.events.Process) | <ul><li>Handles resuming your generators after they `yield` and event</li><li>Adds your generator into the simulation environment</li></ul>
Resource | <p>Representation of limited supply</p><ul><li>Processes `request()` Resources and `release()` them when the process has finished using the resource</li><li>Processes are automatically queued up if insufficient resources are available</li></ul>
`yield` | [`return` for Python generator functions](http://stackoverflow.com/a/231855)
Timeout | <p>An Event which is triggered after a delay<p><ul><li>`yield env.timeout(4)` will delay a process' execution by 4 ticks
`request()` | The interface (along with `release()`) between Resources and your processes

Code | Meaning
--- | ---
`env.process(generator_fn(...))` | <ul><li>Add generator_fn to the simulation Environment</li><li>Trigger an event after generator_fn has resolved</li></ul>
`env.timeout(5)` | Trigger an `Event` after a delay of 5 ticks
`yield <something>` | Suspend the current process until an `Event` is triggered by `<something>`
`yield env.timeout(5)` | Suspend the current process for 5 ticks
`yield env.process(generator_fn(...))` | Suspend the current process until `generator_fn` resolves
`with carwash.machine.request() as request:`<br><span> </span><span> </span><span> </span><span> </span>`yield request` | <ul><li>Suspend the current process until resource (`machine`) is available</li><li>Implicit enqueue</li></ul>
