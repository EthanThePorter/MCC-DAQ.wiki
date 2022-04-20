# Introduction
This software was designed to read data from a Measurement Computing Company (MCC) board, as well as use it to control a number of pumps. Analog input channels on the board are used to read thermocouples and conductivity probes. Analog output channels (VDAC) are used to control the pumps.

# Configuring Code
## Reading Thermocouples 
The Application is currently configured to read a number of channels designated as thermocouples. The list that defines what channels are read is called `self.thermocouple_channels` and is found in the `App` class in the `__init__()` method. The integers in this list correspond to what channels will be read, plotted, and saved.

## Reading Conductivity Probes
The Application is also currently configured to read a number of channels as the output of a conductivity probe. The list that defines what channels are read is called `self.conductivity_channels` and is found in the `App` class in the `__init__()` method. The integers in this list correspond to what channels will be read, plotted, and saved.

## Controlling Pumps
Pumps can be controlled by adding their VDAC channel to the `self.pump_VDAC_channels` list found in the `App` class in the `__init__()` method. Any integers in this list will automatically have a dialog created to control them in the **Pump Control** menu. 

For every VDAC channel added to this list, a set of calibration values must be added to convert the desired flowrate to a voltage. These calibration values were collected by plotting the voltage (V) inputted into the pump against the measured flow rate(mL/min). A linear equation can be obtained from this plot to act as a calibration curve. For more information on the calibration curve [Click Here](https://github.com/EthanThePorter/MCC-DAQ/blob/master/calibrations/Pump%20Calibration.xlsx). 

For example, if you wanted to control a pump connected to VDAC 3 with a calibration curve slope of 0.049 and a y-intercept of 2.41:
`
`self.pump_VDAC_channels = [3]`
`self.pump_calibration = {3: (0.049, 2.41)}`
`











