## Selecting Buffer:

### Via command line **(Overrides config file)**:

These will override what is present in the cfg files
* ``--bsize`` Buffer size (default= In Config) 
* ``--btype`` Buffer type (default= In Config) (ER-v0 / PER-v0)

### Via agent config file:  **(ER-v0/PER-v0):**
 
* ``buffer_type`` Either ER-v0 or PER-v0
 
Defaulted to experience replay buffer
 
## Config Files:
 
**ER/PER** configuration variables

* ``buffer_capacity`` Default 1000000

 
**PER** has two versions which can be changed in the associated cfg files **(proportional/rank)**
 
* ``prioritization_type`` Either proportional or rank
* ``alpha`` Depends on prioritization_type (0.6/0.7)
* ``beta`` Depends on prioritization_type (0.4/0.5)
* ``beta_increment`` Default 0.001
 
**Proportional** has default values of alpha: 0.6 and beta: 0.4 

**Rank** has default values of alpha: 0.7 and beta: 0.5
 
## Command Line Additions:

 
 
### Example script with new command line overrides:

` python -O drivers/run_continuous.py --agent KerasTD3-v0 --env HalfCheetah-v4 --btype PER-v0 --bsize 1000000 --nepisodes 1000 `