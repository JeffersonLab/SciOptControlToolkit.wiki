# Framework
## Drivers
## Agents
## Environments

# Monitoring
The current code leverage [tensorboard](https://www.tensorflow.org/tensorboard/get_started) to monitor the training process.
This currently include key learning parameters in the TD3 agent and the driver.
Examples include:
* Actor loss
* Critic losses
* Actions
* Reward

After executing the driver, run the following command to see the results from tensorboard:
``tensorboard --logdir ./results/``

# Example application execution

## Circle Optimization Problem
``python -O drivers/run_continuous.py --env DnC2s-Circle2D-Statefull-v0 --nepisodes 100000``

## OpenAI Pendulum-v1 Control Problem
``python -O drivers/run_continuous.py --env Pendulum-v1 --nepisodes 100``

## OpenAI Mujoco Half-Chetah-v4 Control Problem
``python -O drivers/run_continuous.py --env HalfCheetah-v4 --nepisodes 1000``