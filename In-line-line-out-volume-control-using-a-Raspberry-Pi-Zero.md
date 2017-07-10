**Aim:** To be able to change the volume of an audio line out signal using a variable resistor on a Raspberry Pi Zero.   The Pi will have an 3.5 mm male audio connector as input and a 3.5 mm female audio connector as output. 

I'll be using an MCP4251-104 which provides a resistance range of 80 to 120 kOhms. If you want to change the volume of a headphone signal, which has much lower impedance the MCP4251-502 is more appropriate, providing a variable resistance between 4 and 6 kOhms. 

![MCP4251](https://github.com/henrikmelin/twox/blob/master/resources/MCP-4251-104-SPI.jpg)