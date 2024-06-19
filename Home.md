Welcome to the sugarscape wiki!

# Home

Introduction: 
This reimplementation of Sugarscape is an agent-based simulation platform exploring how societies might express emergent behavior based solely on the actions of individual agents. Sugarscape is a two- dimensional n x m grid landscape, where each _grid cell contains some amount of the available resources sugar and spice. These resources are metaphors for wealth and are gathered by agents who then consume sugar and spice over time. In Sugarscape agents can lead long, rich lives where they interact with the environment and other agents.


## Tutorial

### Required Installations:
Bash 4.3 (or greater)
Python 3
TkInter for the GUI

To download the Sugarscape software, clone the repository from GitHub:
```
git clone https://github.com/nkremerh/sugarscape.git
cd sugarscape
```

### Setup Environment:
Run the setup command to check for local installations of Bash and Python and configure the necessary aliases.
`make setup`

### Run Simulation: 
To run the Sugarscape simulation with the default settings and store the log results in log.json, use:
`make test`

### Edit Configuration: 
Open the config.json file and modify the agentDecisionModels to use the "rawSugarscape" decision model. The configuration should look like this:
```
{
    "dataCollectionOptions": {
        ...
        "decisionModels": [["rawSugarscape"]],
        ...
    },
    "sugarscapeOptions": {
        ...
        "agentDecisionModels": ["rawSugarscape"],
        ...
    }
}
```
Run the simulation with the updated configuration using: 
`make test`


### Changing Seed Configuration
To change the seed configuration and run the simulation with a different set of seeds, follow these steps:

Edit Configuration: Open the config.json file and modify the numSeeds and any other relevant options under the dataCollectionOptions section. For example:
```
{
    "dataCollectionOptions": {
        ...
        "numSeeds": 200,
        ...
    }
}
```
Generate the new set of random seeds by running the following command:
`make seeds`
This will generate a set of 200 random seeds for the simulation and store the results in the data directory. Run the simulation with the new seeds.

To set a fixed seed to ensure reproducibility, follow these steps:

Edit Configuration: Open the config.json file and modify seed and any other relevant options under the sugarscapeOptions section.
For example:
```
{
    "sugarscapeOptions": {
        ...
        "seed": -1,
        ...
    }
}
```
Run the simulation using the fixed seed by executing the following command:
`make test`
If the seed is set at `-1`, it indicates that a random seed should be generated each time the simulation runs, resulting in different outcomes for each run. However, you can set the seed to any other number to achieve consistent results with a different initial condition.

Setting the seed at -1, numSeeds at 200:

![Seed -1](https://github.com/hadiyachishti/sugarscape/blob/d96fe861a4d8eabef1e771975244c7e9ed4b3b76/seed-1.png)  




Setting the seed at 1, numSeeds at 200:

![Seed 1](https://github.com/hadiyachishti/sugarscape/blob/d96fe861a4d8eabef1e771975244c7e9ed4b3b76/seed1.png)  




Setting the seed at 50, numSeeds at 200:

![Seed 50](https://github.com/hadiyachishti/sugarscape/blob/d96fe861a4d8eabef1e771975244c7e9ed4b3b76/seed50.png)  




Setting the seed at 100, numSeeds at 200:

![Seed 100](https://github.com/hadiyachishti/sugarscape/blob/d96fe861a4d8eabef1e771975244c7e9ed4b3b76/seed100.png)  


