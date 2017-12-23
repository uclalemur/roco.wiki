To open this interface, start the server, go to locahost:8000/new, click the + button to add a new tab, and select Composite Component. The tab name does not matter.

You should see the following screen.
```
INSERT PICTURE 1
```
Here, the green Block on the workspace will be your container component. All the modules you wish to add to your robot will be dragged in to the container component from the toolbar on the left. The container component is used to created a new module using preexisting modules. You can add more outputs to the component by clicking the cog on the top left of the block and dragging the block labelled "output" from the left, and snapping it under the block labelled "component" on the right. To add more inputs, look at the description for category 4.

The toolbar has 4 permanent categories and 1 optional one:
1. Code
    * The Code category contains modules that only have an effect on the code subsystem. For example, a module that adds two numbers could not logically manifest itself in the Wiring instructions or in the Mechanical Subsystem. 
2. Electrical
    * The Electrical category contains modules that only affect the electrical subsystem. This includes components such as Servo motors and LED's.
3. Code / Electrical
    * The Code/Electrical category contains those modules which affect both the code and the wiring instructions. This normally includes composite components that consist of Electrical and Code Modules. For example, a Driven wheel might include a wheel driver that controls the speed at which the motor turns, and a motor that turns the physical wheel.
4. Other blocks
    * This category only contains the inherit input block. This block will be used in the situation where you're making a component that will itself be used as a module in another robot. In this case, you would use the inherit interface block in all the inputs that you want to be transferred to the parent composite component. Otherwise, inputs which have been left unfilled will be ignored, and will not be able to accept values in the composite components it a part of.
5. Blocks
    * This category will appear if any of the blocks that have been dragged into the container component have outputs. In order to connect the outputs of one module to the inputs of another module, open the blocks category and expand the tab containing the name of the component. This will reveal multiple output stubs which can be dragged and placed into the inputs of other blocks. 

If this doesn't make sense, walk through the examples.


