Welcome to the sugarscape wiki!

# Home

Introduction: 
This reimplementation of Sugarscape is an agent-based simulation platform exploring how societies might express emergent behavior based solely on the actions of individual agents. Sugarscape is a two- dimensional n x m grid landscape, where each _grid cell contains some amount of the available resources sugar and spice. These resources are metaphors for wealth and are gathered by agents who then consume sugar and spice over time. In Sugarscape agents can lead long, rich lives where they interact with the environment and other agents.


## Tutorial

### Required Installations:
Bash
Python 3
TkInter for the GUI

To download the Sugarscape software, clone the repository from GitHub:
```git clone``` 
https://github.com/nkremerh/sugarscape.git
```cd sugarscape```

### Setup Environment:
Run the setup command to check for local installations of Bash and Python and configure the necessary aliases.
```make setup```

### Run Simulation: 
To run the Sugarscape simulation with the default settings and store the log results in log.json, use:
```make test```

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
```make test```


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
```make seeds```
This will generate a set of 200 random seeds for the simulation and store the results in the data directory. Run the simulation with the new seeds.



