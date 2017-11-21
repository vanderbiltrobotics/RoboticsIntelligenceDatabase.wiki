# What is Linear Control Theory?
> Control theory in control systems engineering deals with the control of continuously operating dynamical systems in engineered processes and machines. The objective is to develop a control model for controlling such systems using a control action in an optimum manner without delay or overshoot and ensuring control stability.

(Wikipedia)

In more simple terms, control theory is about accurately and precisely controlling the state of dynamic systems. A dynamic system could be something as a simple as a motor or something as complex as an entire robot.

[[https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/Feedback_loop_with_descriptions.svg/800px-Feedback_loop_with_descriptions.svg.png]]

Figure 1: Block Diagram of a feedback loop (Wikipedia)

The controller is responsible for measuring the process variable (PV) and comparing it to a reference/set point (SP). The difference between the process variable and set point is called the error (or SP-PV error). The error is used to generate an input to the system, whose response is again measured by a sensor and fed back into the controller.