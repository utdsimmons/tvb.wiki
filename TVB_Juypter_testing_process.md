### python script to run simulation

I have uploaded an ipynb script in this repo. This script is designed to conduct an entire simulation process via tvb. 

The structure of the script is 

* 1) install/import tvb-library

```
# import tvb library
%pip install tvb-library
%pylab inline
import os
from tvb.simulator.lab import *
LOG = get_logger('demo')
import pickle as cPickle
from tvb.simulator.models.stefanescu_jirsa import ReducedSetHindmarshRose
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.pyplot import figure
```
After running it, we will have all the package we required for the simulation.

* 2) import data
```
# download the data set and get the path
! wget -c -O connectivity_66.zip --no-check-certificate https://raw.githubusercontent.com/utdsimmons/tvb/main/testing_data/connectivity_66.zip
path = os.path.abspath("connectivity_66.zip")
print(path)

```
We will try to use the connectivity zip file to simulate brain signals, so the first step is to download the file from github.


* 3) set up parameters

```
# The main simulation parameters
sim = simulator.Simulator(
    model=ReducedSetHindmarshRose(), 
    connectivity=connectivity.Connectivity.from_file(path),                      
    coupling=coupling.Linear(a=np.array([0.02])),
    simulation_length=1e3,
    integrator=integrators.HeunStochastic(dt=0.01220703125, noise=noise.Additive(nsig=np.array([0.00001]), ntau=0.0,
                                                                                random_stream=np.random.RandomState(seed=42))),
    monitors=(
       monitors.TemporalAverage(period=1.),
       monitors.Raw(),
       monitors.ProgressLogger(period=1e2)
    )
).configure()

```
Then what we need to do is to set up all the simulation parameters in our model. I have already set them up for the simulation so we can just run it.


* 4) run simulation

```
# Run the simulation
(tavg_time, tavg_data), (raw_time, raw_data),_ = sim.run()
```

Then Run the simulation.



* 5) visualization

```
# results visualization
figure(figsize=(10, 5))
plt.plot(raw_time * 1e-3, raw_data[:, 0, 4, 0], "r", alpha=0.3)
plt.plot(raw_time * 1e-3, raw_data[:, 0, 5, 0], "k", alpha=0.3)
plt.title('Initial transient in RAW')
plt.xlabel('Time (s)')
plt.grid(True);
```

If all the steps are correct, we will see the signal graphs


* 6) set up branching & loading previous states

```
# using pickle to do the branching
sim_state_fname = 'sim_state.pickle'

with open(sim_state_fname, 'wb') as file_descr:
    cPickle.dump({
        'history': sim.history.buffer,
        'current_step': sim.current_step,
        'current_state': sim.current_state,
        'rng': sim.integrator.noise.random_stream.get_state()
    }, file_descr)

```

One another thing is about branching. Branching is a process to load the previous simulation state and continue signal simulation. The chunk above is to load the simulation state.

```
!ls -lh sim_state.pickle
```
we need to make sure that there is a pickle file for storing and loading all the states.
```
# clear the previous simulation
del sim
```
After that, we need to delete the previous simulation and conduct a new one



* 7) set up parameters again

```
# setting parameters again
sim = simulator.Simulator(
    model=ReducedSetHindmarshRose(), 
    connectivity=connectivity.Connectivity.from_file(path),                      
    coupling=coupling.Linear(a=np.array([0.02])),
    simulation_length=1e3,
    integrator=integrators.HeunStochastic(dt=0.01220703125, noise=noise.Additive(nsig=np.array([0.00001]), ntau=0.0,
                                                                                random_stream=np.random.RandomState(seed=42))),
    monitors=(
       monitors.TemporalAverage(period=1.),
       monitors.Raw(),
       monitors.ProgressLogger(period=1e2)
    )
).configure()

```

It is a similar process with step2, which is designed to set up all the parameters for simulation.

```
* 8) load the previous states
# loading the previous states
with open(sim_state_fname, 'rb') as file_descr:
    state = cPickle.load(file_descr)

sim.history.buffer = state['history']
sim.current_step = state['current_step']
sim.current_state = state['current_state']
sim.integrator.noise.random_stream.set_state(state['rng'])

```
For the new simulation, we need to load the previous state so that we can make continuous simulation.

* 8) run simulation again

```
# run simulation again
(tavg_time, tavg_data), (raw_time, raw_data),_ = sim.run()
```

Run the simulation again

* 9) visualization

```
# visualize the results
figure(figsize=(10, 5))
plt.plot(raw_time * 1e-3, raw_data[:, 0, 4, 0], "r", alpha=0.3)
plt.plot(raw_time * 1e-3, raw_data[:, 0, 5, 0], "k", alpha=0.3)
plt.title('Continued RAW')
plt.xlabel('Time (s)')
plt.grid(True);
```

If everything is good, we should see the brain signals graphs now.


It is worth noting that this testing ipynb is designed to conduct a single case simulation. In real project, I will generally run simulation for hundreds of subjects with their connectivity data.