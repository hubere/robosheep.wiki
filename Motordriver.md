The motordriver is responsible for controling the motors of robosheep. 
An esp8266 is used to connect to WLAN and drive a [DualMC33926MotorShield ](https://www.pololu.com/product/2503)motorshield.
The programm running on esp8266, Motordriver.ino, is downloaded with Arduino-IDE and is located in [sketchbook/Motordriver](https://github.com/hubere/robosheep/tree/master/sketchbook/Motordriver) 

How to use it:
Upon power up, esp8266 connects to WLAN and runs a little web-server. 
You can find esp8266 (Expressif) with fing and get it's IP-address.
Browse the ip-address.

Troubleshooting:  
If esp8266 does not answer to its ip-address, connect it via USB, restart it and watch serial monitor.  
Open Adruino-IDE, select _Tools -> NodeMCU 1.0 (ESP-12E Module)_  
Open serial monitor, select _Tools -> serial monitor_ with 115200 baud  

Setup development environment:
- install Arduino
- Add Board esp8266 (see [here](http://www.arduinesp.com/getting-started))
- In Ubuntu, use /dev/ttyUSB0 (see 'dmsg')
- If `Error opening serial port '/dev/ttyUSB0'`; do a `sudo chown edi /dev/ttyUSB0`




