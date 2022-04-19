# Introduction
This software was designed to read data from a Measurement Computing Company (MCC) board, as well as use it to control a number of pumps. Analog input channels on the board are used to read thermocouples and conductivity probes. Analog output channels (VDAC) are used to control the pumps.

# Usage
## Reading Thermocouples 
The Application is currently configured to read a number of channels designated as thermocouples. The list that defines what channels are read is called `self.thermocouple_channels` found in the App class in the __init__() method.






