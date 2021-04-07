# Sensor
This component simulates a sensor. It is a Header only Library.   
The communication with the sensor is based on the Observer Pattern.   
The Observer is called SensorListener in reference to the java API.

The management of the observers is based on "Policy Based Design" according to Alexandrescu, a static variant of the strategy pattern.   
Two policies are provided for the ObserverPolicy: 
* The ListenerSingleRawPointerPolicy manages one listener as a native pointer SensorListener*.
* The ListenerMultiple policy manages a list of listeners either as native pointer SensorListener* or as std::weak_ptr\<SensorListener\>.   
The type is passed to the policy as a template argument.

![Observer Pattern and Policy Based Design](https://github.com/GerdHirsch/TrafficControlSystem/blob/master/Sensor/Model/SensorClassDiagram.png)

Examples can be found in [main.cpp](https://github.com/GerdHirsch/TrafficControlSystem/blob/master/Sensor/main.cpp) in `demoSingleRawPointer()`, in `demoMultipleRawPointer()` and in `demoMultipleSmartPointer()`.    
The Implementations can be found in `Sensor.h` and in `ListenerSingleRawPointer.h` and in `ListenerMultiple.h`