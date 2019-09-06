Welcome to the AntTracker

     Eric Stockenstrom - First code June 2017, version 2.00 March 2019
 
See [RC Groups - Build a Tracker](https://www.rcgroups.com/forums/showthread.php?2942118-Build-a-Reliable-and-Cheap-Antenna-Tracker-this-Weekend-%C2%96-by-zs6buj)
    
This application reads serial telemetry sent from a flight controller or GPS. The module 
calculates where an airbourne craft is relative to the home position. From this it 
calculates the azimuth and elevation of the craft, and then positions azimuth and 
elevation PWM controlled servos to point a direction high-gain antenna for telemetry, 
RC or/and and video.

Version 2.00 supports Mavlink 1 & 2, FrSky D, X and S.Port Passthrough, and LTM.
Version 2.11 and later supports the ESP32 Dev Board board with WiFi or Bluetooth telemetry input

Includes support for 0.96 Inch I2C OLED Display Module

MSP still outstanding