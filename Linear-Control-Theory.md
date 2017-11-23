# What is Linear Control Theory?
> Control theory in control systems engineering deals with the control of continuously operating dynamical systems in engineered processes and machines. The objective is to develop a control model for controlling such systems using a control action in an optimum manner without delay or overshoot and ensuring control stability.

(Wikipedia)

In more simple terms, control theory is about accurately and precisely controlling the state of dynamic systems. A dynamic system could be something as a simple as a motor or something as complex as an entire robot.

[[https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/Feedback_loop_with_descriptions.svg/800px-Feedback_loop_with_descriptions.svg.png]]

Figure 1: Block Diagram of a feedback loop (Wikipedia)

The controller is responsible for measuring the process variable (PV) and comparing it to a reference/set point (SP). The difference between the process variable and set point is called the error (or SP-PV error). The error is used to generate an input to the system, whose response is again measured by a sensor and fed back into the controller.

One example of a control system is the cruise control on a car. The cruise speed the driver sets is the set point. The cars ECU (electronic control unit) will constantly monitor the speed of the the car, which is the process variable (PV). The error is used to determine whether the car should increase the throttle, reduce the throttle, or brake.

This is an example of a single-input single-output (SISO) controller. More complicated systems may utilize multiple-input multiple-output (MIMO) controllers.

## "Bang Bang" Controller
Bang bang controllers are one of the simplest types of controller. The controller simply switches to a constant control input until the set point is reached, after which is switches to zero control input. For example, take a motor that needs to turn exactly 360 degrees. The controller will first set a constant power output to the motor. Once the encoder reads 360 degrees, it will turn off the motor. In an ideal system with no inertia, this would result in near-perfect control. However, due to latency in the controller processing and the acceleration/deceleration of the motor, bang-bang controllers tend to overshoot past the reference point.

[[https://github.com/vanderbiltrobotics/RoboticsInteligenceDatabase/blob/master/Linear%20Control%20Theory/Bang-Bang%20Controller%20pos%20v%20time%20graph.PNG]]
Figure 2: Position vs. Time graph of a typical Bang-Bang controller

### Advantages
* Very simple control algorithm, not compute intensive

### Disadvantages
* Tends to overshoot the set point

