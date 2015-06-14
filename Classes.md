The classes in the model are divided into packages:

- Data components
- Managers
- Entities
- Behavior

# Data components
These are the classes that the entities use to perform their tasks.

- ObservationList
- PayoffList
- Event
- EventList
- Operation
- Contract
- Problem

# Managers
These classes are used to support the functioning of the simulation process

- Information
- DecisionRule
- Strategy
- InputData
- ItemSetting
- ProgramSettings
- Realization

# Entities
These classes are the entities that interact in a realization of a game

- Principal
- Agent
- Nature
- Player
- Infrastructure

# Behavior
This package contains the classes (DecisionRule and Strategy classes) that define the behavior of the different player's faculties.

- Principal
- Agent
- Nature