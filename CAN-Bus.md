## What is CAN Bus?
A Controller Area Network (CAN Bus) is a fault-tolerant communication protocol and electrical standard for connecting microcontrollers and embedded systems. It is similar to more prevalent Ethernet networks but its simplicity and robustness makes it more widely used in industrial control networks. Cars usually contain multiple CAN networks for connecting all of the microcontrollers that make it work.

The robotics team uses CAN bus for communicating with our motor controllers. It allows us to control all of the motors on the robot with just a two-wire interface and greatly reduces the number of wires which need to be run back to the main computer. Additionally, the CAN bus is bi-directional which allows the same bus to send commands and receive feedback from sensors. In the future, we could create our own CAN devices for communicating with other devices and sensors on the robot.

If you want to know all of the details of how CAN actually works you can read about it on the it's [Wikipedia page](https://en.wikipedia.org/wiki/CAN_bus). However, the vast majority of the information available is unnecessary and confusing for how we actually use it. This article will be much more useful because I have diluted it to just the details relevant to our use case. I will also include guidance that is outside of the actual CAN standard.

## Bus Topology

## Bus Termination

## Cable selection
- What is a differential pair
- Twisted shield pair

## Interfacing with the CAN Bus
- CAN Hats
- CANable (Link to documentation on how to program it)
- Hero Board

## CAN in Linux
- SocketCAN
- Bringing up a CAN interface (Configuing speed)
- Automatically Bringing up the interface
- Useful commands (Check bus utilization)