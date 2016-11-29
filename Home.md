Welcome to the common_interfaces wiki!

This package defines classes that are used for inter-subsystem communication in Agent/Orocos - based approach.

# Template classes
The package contain some template classes that can be used in all subsystems for inter-subsystem communication.

## Inter-process communication
As subsystem can be implemented as a separate process, inter-process communication can be realized using classes:
* `InterfaceRx` defined in `common_interfaces/interface_rx.h`,
* `InterfaceTx` defined in `common_interfaces/interface_tx.h`

They use shared memory real-time communication buffers (single writer, multiple readers).

Both `InterfaceRx` and `InterfaceTx` are derived from `RTT::TaskContext` class, thus they can be run as Orocos components.

The template is defined as `template <class Container>` where the class *Container* is the data structure for communication channel.

### InterfaceRx
The component `InterfaceRx` reads data from the channel (blocking and non-blocking behavior is supported), writes new data to Orocos port `msg_OUTPORT` and executes its peers (i.e. another `RTT:;TaskContext` classes that were added to it before `configureHook()`).

Three properties are defined for `InterfaceRx`:
* `channel_name` is the name of the channel,
* `event_port` indicates that component should be updated when new data is present,
* `always_update_peers` indicates that peers should be updated even if new data in not present (it is useful if `event_port` is set to false and the communication component has periodic activity).

All those properties have to be set before call to `configureHook()`. Also, they can be set using ROS parameter.

### InterfaceTx
The component `InterfaceTx` reads data from Orocos port `msg_INPORT`, and writes the data to the channel.

One property is defined for `InterfaceTx`:
* `channel_name` is the name of the channel.

The property has to be set before call to `configureHook()`. Also, it can be set using ROS parameter.

## ROS message composition/decomposition
TODO

# Usage
TODO

# Unit tests

The package contains unit tests for:
* ROS msg concate from Orocos ports,
* ROS msg split into Orocos ports.

To build unit tests run:  
catkin build --make-args tests

To execute the tests run:  
catkin build --make-args test -- common_interfaces

