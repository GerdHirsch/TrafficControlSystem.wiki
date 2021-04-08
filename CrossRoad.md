# Purpose
this Library simulates a third party component to be buyed in the context of the make or buy decision.
to download the EA model for this library choose Model.*.xmi right click on raw->save link as.. and import the xmi file into EA
[download model](https://github.com/GerdHirsch/TrafficControlSystem/raw/master/CrossRoadLib/Model/CrossRoadLib.xml)
## Tests
can be found in [CrossRoadCute](https://github.com/GerdHirsch/TrafficControlSystem/tree/master/CrossRoadCUTE)
## Contract

The CrossRoad requires a Timer object and three TrafficLight objects with the depicted Interface and Contract below:

![CrossRoad Class Diagram](https://github.com/GerdHirsch/TrafficControlSystem/blob/master/CrossRoadLib/Model/CrossRoadClassDiagram.png)

## CrossRoad Behaviour
The behavior of the crossroad is shown in the CrossRoadStateMachine diagram below:

![CrossRoadStateMachine](https://github.com/GerdHirsch/TrafficControlSystem/blob/master/CrossRoadLib/Model/CrossRoadStateMachine.png)
## Timing
An example Timing Diagram is shown below:

![CrossRoadTimingDiagram](https://github.com/GerdHirsch/TrafficControlSystem/blob/master/CrossRoadLib/Model/CrossRoadTiming.png)