The classes in the model are divided into packages:

- Data components
- Managers
- Entities
- Behavior

# Data components
These are the classes that the entities use to perform their tasks.

- Observation
- ObservationList
- PayoffList
- PaymentSchedule
- Transaction
- Event
- EventList
- Message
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
- Experiment
- Faculty
- FileInfo
- Function
- GameEvaluation
- Optimization
- TypedClass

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
  - Contract offer
  - Inspection
  - Penalty fee
- Agent
  - Mandatory maintenance
  - Voluntary maintenance
- Nature
  - Shock