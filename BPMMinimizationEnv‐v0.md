# BPMMinimizationEnv Documentation

## Overview
`BPMMinimizationEnv` is a custom environment class for reinforcement learning, developed using the OpenAI Gym interface. It is designed to simulate the minimization of beam position monitor (BPM) readings in a beamline setup, using EPICS for control and monitoring.

## EPICS Simulator

This environment is designed to run with the EPICS simulator provided by Oak Ridge National Lab

Follow the installation process found here: [PyOrbit Virtual Accelerator](https://github.com/PyORBIT-Collaboration/virtual-accelerator/tree/main)

Once installed, place the following file in MEBT_bad.dat in the ./EPICS/ folder if available. This will provide the initial conditions required for the simulator.

Run the simulator in a separate terminal using the following command:

```
python virtual_accelerator.py --debug --bunch MEBT_bad.dat --sequences MEBT
```

## Example application execution

### BPM Minimization Problem
``python -O drivers/run_continuous.py --env BPMMinimizationEnv‐v0 --nepisodes 500 --nsteps 20``

Please refer back to the [SciOptControlToolkit Overview](https://github.com/JeffersonLab/SciOptControlToolkit/wiki/Overview) for more detailed instructions.

## Methods

### `__init__(self)`
Initializes the environment, setting up EPICS variables for correctors and BPMs, and defining the action and observation space.

### `step(self, action)`
Applies an action (corrector adjustments), retrieves the new state from BPM readings, computes the reward, and checks if the episode has ended.

### `reset(self)`
Resets the environment to a default state, typically at the start of a new episode.

### `render(self, mode='console')`
(Optional) Method for rendering the environment's state. Currently, this is not implemented but can be used for future visualization purposes.

### `close(self)`
Cleans up resources if necessary. Currently, it's a placeholder for future implementation.

## Class Attributes

- `correctors`: List of strings representing the EPICS variables for the correctors.
- `correctors_set`: Corresponding setpoint variables for each corrector.
- `bpms`: BPM EPICS variable names for reading beam positions.

## Action Space
The action space is a 12-dimensional Box space (ranging from 0 to 1), representing the control of corrector settings.

## Observation Space
The observation space is a 24-dimensional Box space, combining the current corrector positions with BPM readings.

## Reward Mechanism

### Overview
In `BPMMinimizationEnv`, the reward is calculated based on the BPM (Beam Position Monitor) readings, which represent the beam alignment in a particle accelerator or similar system. The goal is to minimize these readings, indicating better alignment.

### Calculation
The reward is computed at each step of the environment and is designed to encourage the minimization of BPM readings. It is calculated as follows:

```python
reward = -1 * np.mean(bpm_readings**2)
```

Here, `bpm_readings` is an array containing the current readings from all BPMs. The reward is the negative of the mean of the squared readings. This formulation ensures that the reward is higher (less negative) when the BPM readings are closer to zero, thus encouraging the agent to minimize these readings.

### Design Implications
With this reward structure, the reinforcement learning agent is incentivized to find actions (corrector adjustments) that lead to the lowest possible BPM readings, aligning with the primary objective of the environment – to minimize beam deviations.


## Test Usage

To integrate `BPMMinimizationEnv` into your project:

```python
from BPMMinimizationEnv import BPMMinimizationEnv
```

Create an instance of the environment and use it with the standard OpenAI Gym interface:

```python
env = BPMMinimizationEnv()
state = env.reset()
for _ in range(100):
    action = env.action_space.sample()
    state, reward, done, info = env.step(action)
env.close()
```

In this case, the action is randomly sampled from the environment. 
Shown below, a custom function can be placed here to generate actions.

```python
for _ in range(100):
    action = your_custom_action_function()
    state, reward, done, info = env.step(action)
env.close()
```

## Dependencies
- `epics`: For interfacing with control systems.