One of the components currently in our library is the Servo. This is a continuous rotation servo motor, which is capable of maintaining a close to constant angular velocity in the forward and backwards directions. This is a purely electrical device and is represented by a group of pins in the library. 

Another key component is the Servo Driver. This is a code component that runs on the microprocessor and drives the continuous rotation servo at a specified speed through a specified pin on the MCU. 

In this tutorial, we will create a new component that combines the Servo and the Servo Driver to create a Driven Servo. This encapsulation allows users of this composite component to forget about the divide between the electrical and code subsystems, and use the 