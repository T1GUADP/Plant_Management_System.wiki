# Project Overview #
This project was created for an engineering module at Glasgow University called Real Time Embedded Programming.  The criteria we had to meet for the project were to use a Raspberry PI to measure a physical value, plot it on a screen and allow mouse interaction.  The sample rate had to be at least 100Hz.  As the Raspberry PI does not have dedicated analogue inputs, this required building an Analogue-to-Digital Converter (ADC) board. The application could not be trivial, and was to be completed in groups of three.  One person was given responsibility for the hardware and design of the PCB, one person performed the programming and one person prepared the documentation.  

# Team Members #
* Daniel Gerlei - Hardware
* Philip Westphal - Software
* Alison Symon - Documentation


Although one member took responsibility for each task, the work was completed collaboratively.
# Introduction # 
The aim of this project was to use a Raspberry PI to measure environmental factors, such as light levels, moisture and temperature.  This would then be recorded and plotted by the Raspberry PI on the user interface.  Our use case for this function was a plant monitoring system.  Mouse interaction would allow the user to set desired levels of light and temperature and monitor its progress towards these targets.

Our other main idea was to measure a bio-signal such as EEG or EMG, but we decided that the garden would be more interesting to implement.

## Initial Problems #
The main problem with this idea was that the required sample rate of 100Hz would not be particularly useful in this application.  To get over this problem, we decided to use a moving average, only recording the data once a second.

# Hardware # 
Analogue-to-Digital Converter
We used the recommended AD7705 to convert the analogue sensors into digital numbers that the Raspberry PI GPIO (General Purpose Input/Output) pins could recognise.

## Sensors #
<img src="https://github.com/T1GUADP/Plant_Management_System/blob/hardware/sensor.jpeg" alt="Sensor Board" width="333" height="250">
<img src="https://github.com/T1GUADP/Plant_Management_System/blob/hardware/moisture.jpeg" alt="Water Sensor" width="333" height="250">

For this project we used three sensors, one for moisture, one for light and one for temperature.

*	[Soil Moisture Sensor](http://www.ebay.co.uk/itm/Soil-Moisture-Meter-Testing-Module-Humidity-Sensor-Robot-Car-for-Arduino-F7-/322036123301?_trksid=p2141725.m3641.l6368)
*	Light dependent resistor - from electronics shop
*	[Temperature Sensor](http://uk.farnell.com/honeywell/td5a/sensor-temperature/dp/1608193)

These were all connected to the Raspberry PI through the ADC board.  The temperature and light sensors are analogue, but the moisture sensor is digital.  

## PCB design #

<img src="https://github.com/T1GUADP/Plant_Management_System/blob/hardware/main%20board%20schematic.jpg" alt="Main Board Schematic">
<img src="https://github.com/T1GUADP/Plant_Management_System/blob/hardware/sensor%20board%20schematic.jpg" alt="Sensor Board Schematic">

The design of the PCB was carried out in EAGLE and the files are available [here](https://github.com/T1GUADP/Plant_Management_System/tree/hardware).  

The design is based on the example design, with changes to match our project.  The circuit was built on a breadboard for testing initially.  Both boards were then printed at Glasgow University Electronics Engineering Shop.  The main board is doubled sided, but the sensor board is just single sided.

<img src="https://github.com/T1GUADP/Plant_Management_System/blob/hardware/bread%20board.jpeg" alt="Bread Board" width="333" height="250">
<img src="https://github.com/T1GUADP/Plant_Management_System/blob/hardware/main%20board.jpeg" alt="Main Board" width="333" height="250">

 

# Software #
The programme is written in the C programming language using the Qt creator.  It measures the values from the ADC, and plots them on the screen.

<img src="https://github.com/T1GUADP/Plant_Management_System/blob/hardware/block%20diagram.jpeg" alt="Block Diagram">

There are five main files in the program:
1.	Main
	- Sets up the program by calling the window file, as well as calling the timer to update the graphs
2.	Window
	- Design of the GUI
	- Plots the desired levels for the moisture, temperature and light
	- Chooses the thread to read from at that instance
	- Collects the average from the buffer and draws the graphs, and updates them according to the instructions from Main
3.	ADCreader
	- Takes instructions from Window on which channel to measure according to which thread is active
4.	Datalogger
	- Collects values from the ADC until the process is terminated
	- In each loop the data logger passes the current value of the ADC to the buffer
5.	Buffer
	- A ring buffer that holds 100 values, which the Window function collects and plots
	- Every second the buffer calculates the average which is being held and returns the value to window
## Features #
<img src="https://github.com/T1GUADP/Plant_Management_System/blob/hardware/temp%20plot2.jpeg" alt="Block Diagram">

The user interacts with the Graphical User Interface or GUI.  Just one of the graphs is displayed at a time, with the x-axis representing time, and the y-axis representing the amplitude of the measurement.  All the plots are titled and labelled.  A toggle button is located at the top left corner to switch between the sensors, and therefore switch between the graphs.  Below the graphs, there are spin boxes which allow you to set target values for each of the variables being measured.  Once a value is selected, it plots this on the graph using a red line so you can see the actual light or temperature values changing to try to match the target.
Also in the GUI are buttons which could be used in future versions of the program.  These would manually control the outputs if you wanted to release some water, turn on the light or increase the temperature, overriding the program.

## Testing #
We calibrated the temperature sensors by taking room temperature and body temperature as known values (25ºC & 37ºC).  Using these values will yield accurate values in the range we need.  We calibrated the light sensor using an arbitrary scale, with saturation of the sensor set to 8, and completely blocking the light to the sensor set to 0. Eventually these would need to be calibrated better, but for this project the team felt this was accurate enough. We tested the sensors by holding the temperature sensor and shading the light from the light dependent resistor.  The values on the screen updated accordingly and quickly. A video of the program functioning can be found below.

[![Video of Functions](https://img.youtube.com/vi/O1F-KBJAbUo/0.jpg)](https://www.youtube.com/watch?v=O1F-KBJAbUo)


## Undeveloped Functions #
We did not manage to implement the third sensor in time, for measuring water content of the soil.  We did not complete this sensor as the team did not have time to program the third sensor.  In addition, the sensor we had bought was digital, therefore would be of little use to the functionality of the device and the specification of the project.  The PCB and programming of the system has been designed to allow this sensor to be added later if required.

We also planned to have two threads running at the same time, but the ADC had problems handling this and gave us wrong values when both sensors were operating concurrently.  The programming is set up to facilitate this in the future, with perhaps a different ADC.  We got around this problem by having a toggle switch which switches between the channels, measuring one of the sensors at a time.

## Future Work
In the future, to make this device a fully automated garden, outputs would also need to be added.  A lightbulb that can provide enough light for the plants to grow could be switched on if the light levels dropped below an acceptable level.  A heat lamp could also be added, and a delivery method for water.  In this system, the Raspberry PI would be able to take care of the plant itself with no human interaction apart from refilling the water supply.

Pre-sets of target values for different types of plants could also be added. This means that the user would not need to understand what the plant needed in terms of light, water and temperature, but could just select from a list which would provide the program with the appropriate target values.

# Conclusion #
 This project has allowed the team to further their understanding of using the Raspberry PI to interact with the environment.  It has given us skills in programming, designing PCBs and ownership over the project idea.  The software mostly fulfils our initial goals, with the potential to be more powerful if more time was available.


