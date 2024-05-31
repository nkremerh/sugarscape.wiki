The Sugarscape simulation allows for customization through a JSON configuration file, enabling users to override default settings and explore different scenarios to understand how various factors influence the simulation outcomes.
Below are descriptions of some key configuration options and their importance:

## Agent Properties

Aggression Factor: [0, 0]
Description: Sets the aggressiveness of agents.
Importance: Higher aggression increases the likelihood of combat among agents.
Effect: Influences the frequency and intensity of agent conflicts.

Base Interest Rate: [0.0, 0.0]
Description: Sets the interest rate for lending.
Importance: Affects economic interactions and resource accumulation.
Effect: Determines the cost of loans and economic dynamics.

Decision Model Factor: [0, 0]
Description: Sets the weight of the decision model over biological imperatives.
Importance: Balances rational decision-making with instinctual behaviors.
Effect: Modulates agent behavior complexity.

Decision Models: ["none"]
Description: Defines the decision-making models for agents.
Importance: Determines how agents make choices.
Effect: Influences simulation outcomes based on decision strategies.


## Environment Properties

Equator: -1
Description: Sets the equator for seasonal changes.
Importance: Determines environmental zones.
Effect: Influences resource availability and agent migration.

Height: 50
Description: Sets the height of the environment.
Importance: Determines the vertical size of the simulation space.
Effect: Influences spatial dynamics.

Max Combat Loot: 0
Description: Sets the maximum reward for winning combat.
Importance: Affects incentives for conflict.
Effect: Influences combat frequency and outcomes.

## Simulation Properties

Starting Agents: 500
Description: Sets the initial number of agents.
Importance: Determines the initial population size.
Effect: Influences early simulation dynamics.

Starting Diseases: 0
Description: Sets the number of initial diseases.
Importance: Affects initial health conditions.
Effect: Influences disease dynamics.

Timesteps: 200
Description: Sets the number of simulation timesteps.
Importance: Determines the duration of the simulation.
Effect: Influences the time frame of observed dynamics.
