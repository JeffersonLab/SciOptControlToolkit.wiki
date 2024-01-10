# BPMMinimizationEnv Documentation

## Overview
`BPMMinimizationEnv` is a custom environment class for reinforcement learning, developed using the OpenAI Gym interface. It is designed to simulate the minimization of beam position monitor (BPM) readings in a beamline setup, using EPICS for control and monitoring.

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

## Dependencies
- `epics`: For interfacing with control systems.