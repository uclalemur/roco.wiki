# RoCo: The Robot Compiler
RoCo (Robot Compiler) is an open source, extensible Python library for robot design and prototyping. It aims to allow the concurrent design of robot subsystems through the use of a modular design process.
* [Learn about the motivation behind RoCo](https://github.com/uclalemur/roco/wiki/Motivation)
* [Check our RoCo Live, a web based design tool built on Roco](test)
* [Read the Docs and Get Started](https://github.com/uclalemur/roco/wiki/Documentation)

## The RoCo Philosophy
### Modularity
RoCo is built on the idea of modular, reusable design. Robots in RoCo are built by combining various subcomponents, which can be built from other subcomponents themselves. RoCo components are fully parameterized allowing them to be used and reused in a wide variety of designs.
### Generality
Fabricating robots requires the use of a wide range of media and tools. With RoCo, components contain composables, guidlines that tell the compiler how to convert the logical representation of robots into a wide variety of real physical outputs.
### Extensibility
RoCo makes it easy for users to make their own base components or composables from scratch, allowing you customize RoCo for creating any type of robot.

***
RoCo was developed by [LEMUR](http://uclalemur.com) at UCLA